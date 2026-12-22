# 行止：代码导航

[返回项目首页](../README.md)

应用代码公开于 [个人 Fork：ZhangHuixiang1104/Gonghang](https://github.com/ZhangHuixiang1104/Gonghang)，上游为团队协作仓库 [2116657276/Gonghang](https://github.com/2116657276/Gonghang)。下列链接固定到本次核对版本 `26fafed`，便于对照展示材料。

| 想了解的问题 | 源码入口 |
| --- | --- |
| 小程序与 H5 页面如何组织 | [miniapp/src](https://github.com/ZhangHuixiang1104/Gonghang/tree/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/miniapp/src) |
| 请求、会话与错误如何处理 | [消费者请求层](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/miniapp/src/lib/api.ts) |
| Fastify 如何注册业务与异常处理 | [app.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/app.ts) |
| 前后端共享哪些类型与规则 | [共享契约](https://github.com/ZhangHuixiang1104/Gonghang/tree/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/packages/contracts/src) |
| 账户与流水从哪里读取 | [finance-facts.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/finance-facts.ts) |
| 月度预算如何保存与变更 | [budget-periods.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/budget-periods.ts) |
| 最低余额和日期如何计算 | [cashflow-engine.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/cashflow-engine.ts) · [budget-cashflow.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/budget-cashflow.ts) |
| AI 可以调用哪些工具 | [consumer-planning-tools.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/consumer-planning-tools.ts) |
| 模型与工具如何运行、记录产物 | [consumer-agent-runtime.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/consumer-agent-runtime.ts) |
| 如何约束模型资金解释 | [consumer-agent-response.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/consumer-agent-response.ts) |
| 草稿如何转入用户确认 | [planning-drafts.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/routes/planning-drafts.ts) |
| 最终建单如何复核版本与资金 | [purchase-commit.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/purchase-commit.ts) |
| 重复请求如何复用结果 | [idempotency.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/idempotency.ts) |
| Worker 如何领取与恢复 | [worker-runtime.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/worker-runtime.ts) |
| 支付宝适配如何隔离 | [alipay-sandbox.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/payment/alipay-sandbox.ts) · [channel-worker.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/channel-worker.ts) |
| 商户和审核如何限定数据范围 | [merchant-consumer.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/merchant-consumer.ts) · [budget-review.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/routes/budget-review.ts) |
| 数据库如何逐步演进 | [SQL 迁移目录](https://github.com/ZhangHuixiang1104/Gonghang/tree/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/db/migrations) |
| 当前哪些内容仍待验收 | [04-development.md](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/doc/04-development.md) |

推荐阅读顺序：账户事实 → 预算项目 → 日期计算 → AI 工具与草稿 → 用户确认 → 建单复核 → Worker 与售后。

新消费者以 `budget_periods / budget_items` 为主模型；旧 `plans / plan_items` 仍保留历史兼容路径。新消费者 AI 工具与旧计划 Agent 分开，不能将旧路径的交易工具写成当前消费者工具能力。
