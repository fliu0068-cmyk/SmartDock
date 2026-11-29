# SmartDock 复现摘要（我的理解版）

> 这份笔记是我复现/阅读 ck-ys/SmartDock 后写的摘要，不是原作者文档。
> 原文项目：https://github.com/ck-ys/SmartDock （Apache-2.0）

## 1. 它是什么

- 一个**智能体工作台**：左侧会话、右侧工作区；技能以 Markdown 定义，工具调用可见，写操作先确认再执行。
- 引擎侧：按 `agentId` 注册多智能体，走 ReAct 工具循环；业务能力通过**工具 SPI** 接入，不改引擎核心。
- 底座：RuoYi-Vue-Plus 5.6.1，多租户/权限/字典/调度/监控；技术栈 Java 21、Spring Boot 3.5、Spring AI、AgentScope、PostgreSQL、Redis、Vue 3.5。

## 2. 分层（我读代码后的理解）

```
接入层：Vue 3 工作台 / REST / SSE(AGUI 事件)
应用层：任务服务（状态机/权限/通知）、Agent 运行时（ReAct/工具注册/流式）
扩展层：BizToolProvider（Java SPI，业务工具自动注册）
平台层：RuoYi 底座（多租户/权限/调度/监控）
数据层：PostgreSQL（112 表）+ Redis（会话/缓存/锁）
AI 层：AgentScope + Spring AI（模型访问/计费/额度）
```

## 3. 一次 Agent 请求怎么走

```
用户提问
→ 运行时组装 System Prompt + 历史 + 工具描述
→ 模型决策调用工具
→ 工具注册表鉴权/计费 → 执行业务工具
→ 写操作弹 HITL 确认卡（readOnly=false）
→ AGUI/SSE 流式返回（28 类事件）
→ 记录 token/用量
```

## 4. 关键设计（我认为最值得讲的）

1. **多租户**：`tenant_id` 贯穿 + 租户过滤器；唯一索引带 tenant_id。
2. **状态机 + CAS**：`UPDATE ... WHERE status=旧状态` 防并发重复迁移（我本地验证过 200 并发仅 1 行更新）。
3. **通知幂等**：唯一索引 + `ON CONFLICT DO NOTHING`（3 条通知无重复）。
4. **工具 SPI**：实现 `BizToolProvider` 即注册，业务与引擎解耦。
5. **HITL**：写操作人工确认；权限/事务/审计复用业务侧。
6. **SSE/AGUI**：单向流式、断线续看；28 类事件。
7. **画像引擎**：事件 → 指标 → 快照，可回放/对账。

## 5. 我做了什么

- 跑通环境（JDK 21 + PostgreSQL 17 + Redis + 前端 5188）。
- 阅读并整理发布链路、核心抽象、十道闸、Agent 入口。
- 本地实验：CAS 200 并发、通知幂等、租户隔离等（数据在本地档案）。
- 修了一个前端表单校验 bug（见 README-MY-WORK）。

## 6. 已知边界（诚实）

- 我没有实现上游系统，也没有改后端核心；主要是复现 + 文档 + 一个前端修复。
- 沙箱/多租户/Agent 评测等深层能力没有独立验证。
