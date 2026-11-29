# AdBid 分层 × 请求七步：对着代码走一遍（plan-11）

> 建立：2026-11-28｜用途：把「7 步请求流程」和「5 层架构」对齐；每步给真实类名/文件位置，方便你对着代码看。
> 代码根目录：`/Users/Admin/Downloads/求职与项目/RTB-AdBid项目/code/AdBid`

---

## 0. 先分清两件事：步骤是「时间顺序」，分层是「职责归属」

- **7 步 = 时间顺序**：请求进来后，先发生什么、后发生什么；
- **5 层 = 职责归属**：每段代码「该由谁负责」；
- 所以：**七步是竖着走的时间线，分层是横着切的职责带**；一步可能穿过两层，一层也可能参与多步。

---

## 1. 泳道图（把 7 步放进 5 层）

```
请求
 │
 ├─① 接入层   BidController.bid()                 （controller/BidController.java）
 │              POST /bid、@Valid 校验、封装 ApiResponse、记 wallMs
 │
 ├─② 应用层   BidService.bid()                    （service/BidService.java:126）
 │              requestId、deadline = now + 1000ms、编排下面所有步骤
 │
 ├─③ 领域层   候选检索：dbBreaker.call(adMapper.findCandidates(...))
 │              AdMapper + AdMapper.xml：ad JOIN ad_target ×3 + status=1
 │              + ORDER BY bid DESC + /*+ MAX_EXECUTION_TIME(800) */
 │              TargetingMapper：age 28→"25-30"、gender 1→"male"
 │              ↑ 失败/超时/候选空 → 兜底
 │
 ├─④ 领域层   预算扣减：redisBreaker.call(budgetService.deduct(...))
 │              BudgetService：Lua「GET→校验→DECRBY→INCRBY」
 │              key = budget:{adId}:{yyyyMMdd} / spent:{adId}:{yyyyMMdd}（单位：分）
 │              ↑ 失败/熔断 → 兜底
 │
 ├─⑤ 领域层   二价计费：BidService 计价循环（当前写在 BidService 里）
 │              secondBid = 下一名出价（仅一名则=自己）
 │              price = min(secondBid + minIncrement, 自己的出价)
 │              胜出者 = 降序里第一个"预算充足"的候选
 │
 ├─⑥ 兜底     BidService.buildFallback()
 │              Redis fallback:ad → 取不到用静态 STATIC_FALLBACK
 │              priceMode=2、payPrice=null、绝不返回空
 │
 └─⑦ 异步层   BidService.emit()
                ├─ BidEventPublisher.publish() → Kafka bid_event（fire-and-forget）
                └─ BidDetailBuffer.enqueue(BidLog) → 后台批量 insert bid_log
                Kafka 三消费组：HourlyPreagg / BillingRecon / FreqAntifraud
                ExhaustedBuffer → 后台批量 UPDATE ad.status=3（预算耗尽）
```

---

## 2. 五层职责表（含真实类）

| 层 | 包/类 | 职责 | 对应步骤 |
|---|---|---|---|
| **接入层** | `controller/BidController` | 协议、参数校验、响应封装、wallMs | ① |
| **应用层** | `service/BidService` | 编排、总超时、熔断门、二价、兜底、发事件 | ②⑤⑥⑦ |
| **领域层** | `mapper/AdMapper` + `resources/mapper/AdMapper.xml`、`common/TargetingMapper` | 候选检索（SQL JOIN + ORDER BY + 超时 hint） | ③ |
| **领域层** | `service/BudgetService` | Redis + Lua 原子扣预算、预热、余额 | ④ |
| **异步层** | `service/BidDetailBuffer`、`service/ExhaustedBuffer`、`mq/BidEventPublisher`、`consumer/*` | 本地队列批量落库、Kafka 事件、三消费组 | ⑦ |
| **基础设施** | `config/CircuitBreakerConfig`、`common/breaker/*`、MySQL/Redis/Kafka | 熔断门、连接、中间件 | ③④ |

---

## 3. 对着代码走读的顺序（10 分钟能看完）

1. `controller/BidController.java:28-37` —— 入口，只看它调了谁；
2. `service/BidService.java:126-268` —— `bid()` 主流程：requestId → deadline → 检索 → 预算循环 → 二价 → 兜底 → emit；
3. `service/BidService.java:354-374` —— `retrieveCandidates()`：dbBreaker 包 adMapper；
4. `resources/mapper/AdMapper.xml` 的 `findCandidates` —— 看 JOIN、`MAX_EXECUTION_TIME(800)`、`ORDER BY a.bid DESC`；
5. `service/BudgetService.java:51-67` —— Lua 脚本；`:120` 起 `deduct()`；
6. `service/BidService.java:376-400` —— `buildFallback()`；
7. `service/BidService.java:274-335` —— `emit()`：Kafka + 本地队列；
8. `consumer/*.java` + `mq/BidEventPublisher.java` —— 三个消费组、事件结构。

---

## 4. 为什么这么分层（面试可讲）

1. **职责单一**：Controller 只碰协议；BidService 只编排；BudgetService 只管扣减；AdMapper 只管 SQL——改一处不影响别处；
2. **故障隔离**：DB 熔断门和 Redis 熔断门分开，一个依赖挂了不会误伤另一个（代码里 `dbBreaker` / `redisBreaker` 两个 qualifier）；
3. **可替换**：熔断门有 `LocalBreakerGate` / `SentinelBreakerGate` 两种实现，配置切换；预算实现换成别的也不影响主流程；
4. **异步旁路**：Kafka 和本地队列都包在 try-catch 里，**不阻塞返回**——这是"数据分级"的代码体现。

**诚实点**：当前 `BidService` 有点"厚"（编排 + 二价 + 兜底都在一个类），演示项目为了让链路可读这么写；真实系统会把 `PricingService`、`FallbackService` 拆出去。面试可以主动说这一点，显得你有代码结构意识。

---

## 5. 90 秒"架构 + 七步"讲稿（融合版，背）

> `AdBid 是一个 DSP 侧 RTB 竞价引擎，分五层：接入层 BidController 收请求；应用层 BidService 编排主链路并管 1000ms 总超时；领域层三个组件——AdMapper 用 MySQL 做定向召回（JOIN ad_target + ORDER BY bid DESC + 800ms SQL 超时 hint）、BudgetService 用 Redis+Lua 原子扣预算、二价计费在 BidService 的循环里完成；异步层 BidDetailBuffer 批量落竞价明细、Kafka 发计费事件给三个消费组；基础设施层是 MySQL/Redis/Kafka 和两个独立熔断门。一次请求从 Controller 进，过检索、预算、二价，任何一步失败都收敛到兜底广告，最后异步发事件，主链路不返回空。`

---

## 6. 可能追问

| 追问 | 答法 |
|---|---|
| 为什么 Controller 这么薄？ | 接入层只做协议/校验，业务全在 Service，方便加接口/复用 |
| 为什么二价写在 BidService 里？ | 演示项目为可读性；真实会拆 PricingService（诚实点） |
| 两个熔断门为什么分开？ | DB 慢和 Redis 慢是两类故障，独立熔断避免误伤；实现可切 local/sentinel |
| 本地队列满了怎么办？ | 丢弃明细（可采样），绝不阻塞主链路；计费事件走 Kafka 不丢 |
| 异步发事件失败怎么办？ | fire-and-forget + try-catch；Kafka 失败不影响返回；靠重试/对账补 |
| 这七步和行业七步什么关系？ | 行业七步含媒体/广告位/曝光/结算；AdBid 只覆盖 DSP 内部（第 4 步）和计费事件（第 7 步一部分） |
