# AdBid 分层答疑：每层是什么、应用层编排什么、兜底算哪层、领域层是不是 Service（plan-12）

> 建立：2026-11-28｜对象：AdBid 本地代码（`/Users/Admin/Downloads/求职与项目/RTB-AdBid项目/code/AdBid`）
> 关联：`plan-11-架构与七步映射`、`plan-08-DSP内部链路`。

---

## 0. 先把「请求包装」说清：一次请求的数据形态

```
HTTP JSON
  → Spring MVC 反序列化 → BidRequest（DTO，dto/BidRequest.java）
      @NotBlank slotCode/region；@Min/@Max age/gender；categoryCode/interests
  → @Valid 校验失败 → GlobalExceptionHandler → 400
  → BidController 调 BidService.bid(req)
  → 得到 BidRequest.Result（VO：winner/payPrice/hasAd/fallback/cost…）
  → ApiResponse.ok(result)（统一响应包装，含 code/msg/data/wallMs）
```

- **DTO**：Data Transfer Object，用来接请求/传数据，不含业务逻辑；
- **VO**：View Object，返回给前端看的对象（这里 `BidRequest.Result` 就是 VO）；
- **ApiResponse<T>**：统一响应壳子（code/msg/data）。
- 你说的 "volms" 如果是 "VO"——就是 `BidRequest.Result` 这类**返回数据对象**，不是服务、不是层。

---

## 1. 三层 + 领域层，各自是什么

| 层 | 代码 | 一句话职责 | 不该做什么 |
|---|---|---|---|
| **接入层** | `controller/BidController` | 收 HTTP、参数校验、封装响应 | 不写业务规则、不直接调 DB/Redis |
| **应用层** | `service/BidService` | **编排一次用例**：顺序、超时、兜底、发事件 | 不实现 SQL/Lua 细节 |
| **领域层** | `AdMapper`+`AdMapper.xml`、`TargetingMapper`、`BudgetService`、`Pricing`（暂时在 BidService 里） | 业务规则/领域能力：召回、定向、扣预算、二价 | 不关心 HTTP/JSON |
| **异步层** | `BidDetailBuffer`、`ExhaustedBuffer`、`mq/BidEventPublisher`、`consumer/*` | 主链路返回后的旁路：落库/发事件/消费 | 不阻塞主链路 |
| **基础设施** | `config/CircuitBreakerConfig`、`common/breaker/*`、MySQL/Redis/Kafka | 技术实现：熔断、连接、中间件 | 不写业务规则 |

---

## 2. 应用层（BidService）到底在编排什么？

**不是只写 deadline。** 看 `BidService.bid()`（126-268 行）它做了 7 件事：

1. 生成 `requestId`（日志/对账/事件关联）；
2. 定 `deadline = now + totalTimeoutMs(1000)`（SLA 闸门）；
3. 调 `retrieveCandidates()`（领域层召回；套 DB 熔断）；
4. 候选为空 → 兜底返回；
5. `budgetService.warmBudgets()` 预热预算（best-effort）；
6. **循环候选**：算二价 → 调 `budgetService.deduct()`（套 Redis 熔断）→ 第一个扣减成功者胜出；预算全不足/熔断/超时 → 兜底；
7. `emit()`：发 Kafka 事件 + 竞价明细入本地队列。

> 所以应用层是**用例编排者**：它决定"先做什么、失败怎么办、什么时候放弃"，但不实现"SQL 怎么写、Lua 怎么扣"。

---

## 3. 领域层三个模块（含具体代码）

### 3.1 候选检索（召回）

- **类/文件**：`mapper/AdMapper.java` + `resources/mapper/AdMapper.xml` + `common/TargetingMapper.java`
- **代码**：`AdMapper.xml` 的 `findCandidates`
  ```sql
  SELECT /*+ MAX_EXECUTION_TIME(800) */ ...
  FROM ad a
  JOIN ad_target t1 ON t1.ad_id=a.id AND t1.dim_type=1 AND t1.dim_value=#{region}
  JOIN ad_target t2 ... dim_type=2 ... #{ageBucket}
  JOIN ad_target t3 ... dim_type=3 ... #{gender}
  WHERE a.status=1 AND a.category_code=#{categoryCode}
  ORDER BY a.bid DESC
  ```
- **设计**：
  - 定向过滤 + 排序下推到 SQL（一条 SQL 完成召回+粗排）；
  - `ad` 表不建索引（基线慢，用于对照），`ad_target` 用 `idx_dim_lookup`（筛得准）；
  - 超时下沉 SQL：`MAX_EXECUTION_TIME(800)`（服务端毫秒中断）+ MyBatis `timeout="1"`（客户端秒级保险）；
  - `TargetingMapper` 把请求原始值翻译成 `ad_target` 取值（age 28→"25-30"，gender 1→"male"），保证分桶口径唯一。

### 3.2 预算扣减

- **类**：`service/BudgetService.java`
- **代码**：Lua 脚本（51-65 行）
  ```lua
  local bal = redis.call('GET', KEYS[1])
  if not bal then bal = ARGV[2]; SET ... end
  if tonumber(bal) < amt then return 0 end
  DECRBY KEYS[1] amt ; INCRBY KEYS[2] amt ; return 1
  ```
- **设计**：
  - key = `budget:{adId}:{yyyyMMdd}` / `spent:{adId}:{yyyyMMdd}`，单位"分"避免浮点误差；
  - 校验+扣减+记消耗**一个 Lua 原子完成**，消除"先查后扣"竞态；
  - 检索阶段 `warmBudgets()` 用 SET NX 预热（2 天 TTL），把初始化写挪出热路径；
  - 预算耗尽 → `ExhaustedBuffer` 后台批量把 `ad.status=3`，下轮检索直接排除。

### 3.3 二价计费

- **位置**：**目前在 `BidService.bid()` 循环里（189-258 行）**，概念上属领域规则。
- **代码逻辑**：
  ```java
  secondBid = (i+1 < matched.size()) ? matched.get(i+1).getBid() : candidate.getBid();
  price = secondBid.add(minIncrement).min(candidate.getBid());
  ```
- **设计**：候选按 bid 降序；第一个"预算充足"的候选胜出；成交价 = min(次高价+0.01, 自己的出价)。
- **诚实点**：真实系统会拆 `PricingService`；这里为了可读放在应用层类里。

### 3.4 超时到底算谁的？

- **总超时预算**：应用层（`BidService.deadline`，1000ms）；
- **每依赖超时**：基础设施层——DB 是 SQL hint 800ms + MyBatis 1s；Redis 是 Lettuce `timeout: 200ms`（`application.yml`）；
- **熔断**：基础设施层——`dbBreaker` / `redisBreaker` 两个独立门（`config/CircuitBreakerConfig`，实现可切 local/sentinel）。
- 所以"超时"不是一个模块，是**贯穿三层的横切机制**：应用层定总预算，基础设施层执行单依赖超时。

---

## 4. 兜底到底算哪一层？

**概念上：它是「容错/降级策略」，属于横切关注点，不是独立一层。**
**代码上：它在应用层**——`BidService.buildFallback()`（376 行）：

- 先读 Redis `fallback:ad`，失败/取不到 → 用静态常量 `STATIC_FALLBACK`；
- `priceMode=2`、`payPrice=null`、`hasAd=true`、`fallback=true`；
- 所有失败出口（DB 熔断/超时、候选空、Redis 熔断、预算耗尽、deadline）都调它。

**为什么放应用层**：兜底要"知道整个用例哪些失败出口"，是编排决策；但真实系统会拆 `FallbackService` / 降级组件（领域层或基础设施层），甚至用独立配置中心。面试主动说"现在在 BidService，真实会拆"。

---

## 5. 异步层是干什么的？

- **定位**：主链路返回**之后**的旁路工作，不在 `POST /bid` 的延迟里；
- **组成**：
  - `BidDetailBuffer`：本地有界队列（1 万容量，500 条或 200ms 刷盘）→ 批量 `INSERT bid_log`；队列满直接丢（明细可丢、可采样）；
  - `BidEventPublisher`：Kafka 发 `bid_event`（fire-and-forget、acks=all、幂等生产者、分区键=adId）；
  - `consumer/HourlyPreaggConsumer`、`BillingReconConsumer`、`FreqAntifraudConsumer`：聚合/计费/反作弊三个消费组（手动提交位点 + `processed_event` 幂等）；
  - `ExhaustedBuffer`：预算耗尽状态后台批量回写。
- **为什么单独一层**：**数据分级 + 故障隔离**——计费事件不可丢走 Kafka，竞价明细可丢走本地队列；Kafka 挂了不影响竞价返回。

---

## 6. 「领域层这三步 = Service implement 吗？」

**接近，但不准确。** 用 DDD/分层术语对照：

| 你的说法 | 更准确的说法 | 本项目对应 |
|---|---|---|
| Service implement | 接口 + 实现类（Impl） | 本项目**没有接口**，直接是类 |
| 领域层 = Service | 领域服务（Domain Service） | `BudgetService` 是；`AdMapper` 是仓储/DAO，不是 Service |
| 应用层 = Service | 应用服务（Application Service） | `BidService`（编排用例） |
| Controller | 接入层/适配器 | `BidController` |

一句话：
> **BidService = 应用服务（编排）；BudgetService = 领域服务（业务规则）；AdMapper = 仓储（数据访问）；BidController = 接入适配器。** 三种都叫 "Service/类" 容易混，但职责不同。

---

## 7. 为什么分这三层 + 领域层用意

1. **变更隔离**：换 HTTP 协议只改 Controller；换数据库/加索引只改 AdMapper；换预算实现只改 BudgetService；
2. **可测试**：`BudgetServiceTest` 直接测 Lua 扣减；`BidFlowTest` 测主链路；不用起 HTTP；
3. **可替换/可降级**：熔断门 local/sentinel 可切；Redis 挂了走兜底；DB 慢了下沉 SQL 超时；
4. **领域层用意**：把"业务规则"从"流程编排"里剥出来——规则可复用（别的入口也能调 BudgetService）、可单测、可被多个用例组合；
5. **诚实点**：小项目可以不分层；这里分层是为了链路可读 + 面试能讲清边界。过度分层也会增加跳转成本。

---

## 8. 面试 60 秒版（分层）

> `AdBid 分接入/应用/领域/异步四层。接入层 BidController 只做协议和校验；应用层 BidService 编排用例——生成 requestId、定 1000ms 总超时、调召回、循环扣预算+二价、失败走兜底、最后发事件；领域层是业务规则：AdMapper 用 SQL 做定向召回（超时下沉 SQL），BudgetService 用 Redis+Lua 原子扣预算，二价规则目前在 BidService 循环里；异步层用本地队列落明细、Kafka 发计费事件。兜底是横切策略，代码在应用层 buildFallback，真实系统会拆 FallbackService。`

---

## 9. 可能追问

| 追问 | 答法 |
|---|---|
| 应用层和领域层边界怎么划？ | 应用层管"一次用例的顺序/超时/兜底"；领域层管"业务规则本身"（怎么召回/怎么扣/怎么定价） |
| 为什么 BudgetService 是领域服务？ | 它封装"预算扣减"的业务规则 + 原子性，可被多个用例复用、可单测 |
| AdMapper 为什么不算 Service？ | 它是仓储/DAO，只负责 SQL 与数据映射，不含业务规则 |
| 兜底为什么不独立成层？ | 层是按"职责"切的，兜底是横切策略；可以独立成组件（FallbackService），但不是"层" |
| 异步层失败了怎么办？ | 明细可丢（队列满丢弃）；计费事件 Kafka 重试 + processed_event 幂等 + 对账 |
| 这么多层会不会过度设计？ | 小项目可以合并；分层收益是隔离变更/可测/可替换，代价是跳转变多 |
