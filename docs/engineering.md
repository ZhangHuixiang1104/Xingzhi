# 行止：关键工程设计

[返回项目首页](../README.md)

## 1. 资金计算与 AI 解释分工

`cashflow-engine.ts` 使用安全整数分处理日期事件，计算逐日资金与保留目标余量；`budget-cashflow.ts` 负责组织账户、预算、义务与订单事实。

已由账户侧反映的付款不再作为未发生承诺重复扣除，预计收入只用于独立条件情景。缺少相邻月或有效依据时返回未知，避免将缺数据当作余额为零。

Agent 工具调用这套领域逻辑，模型不承担最终资金核算。输出校验将模型提到的金额和日期与工具事实匹配，不匹配时使用事实模板。它能约束部分数字转述错误，但不能证明回答的全部语义都正确。

阅读：[现金流引擎](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/cashflow-engine.ts) · [预算事实组织](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/budget-cashflow.ts) · [回答检查与模板](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/consumer-agent-response.ts)

## 2. 工具白名单、草稿与执行确认

消费者 Agent 只有四个工具：预算依据、月度流水汇总、登记商品查询和草稿保存。工具参数经 schema 校验；月度汇总限定本人账户与本次选择月份，不传递全部逐笔流水。

草稿与正式预算分别持久化；工具保存草稿不能直接激活预算、建单、付款或退款。运行状态与产物可追踪，代码限制每轮模型调用不超过 8 次、工具调用不超过 20 次，并包含取消、成本预留和结算逻辑。这些是代码中的限制，不代表经过容量测试的性能指标。

阅读：[工具声明](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/consumer-planning-tools.ts) · [运行层](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/consumer-agent-runtime.ts)

## 3. 请求重试与过期确认

`runIdempotent` 在业务事务中，按用户、路由和幂等键取得 PostgreSQL 事务级 advisory lock。若已有记录，相同参数复用已保存响应；参数不同返回冲突；首次执行后保存请求及结果。

最终建单还会对账户、相关周期、购买意图与已有订单加行锁并复核版本、归属和资金依据。幂等控制重放，版本检查防止基于旧事实继续确认，两者承担不同职责。

阅读：[idempotency.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/idempotency.ts) · [purchase-commit.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/purchase-commit.ts)

## 4. 数据库任务、租约与结果复核

Worker 从 `jobs` 与 `operations` 领取符合当前支付环境的任务。领取使用 `FOR UPDATE OF jobs SKIP LOCKED`，设置 60 秒租约并增加租约版本；过期任务可再次领取。

执行过程检查任务、操作租约和业务归属。完成写入要求租约版本仍匹配，避免过期执行者覆盖接管后的结果。Simulation 业务写入与完成事件在相应事务中处理；Sandbox 走独立渠道处理与复核路径，不能把网络请求当作可由数据库回滚的操作。

对于付款、关单或退款结果未知的情况，保留原业务号与状态，通过查单、退款查询或人工任务继续核对。任务恢复不等于任意重放外部金融动作。

阅读：[worker-runtime.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/worker-runtime.ts) · [channel-worker.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/channel-worker.ts)

## 5. 会话、资源归属与跨角色权限

服务端保存会话摘要、有效期与撤销状态；H5 可用 Cookie，小程序使用显式 Bearer 会话。角色来自后端会话，不能由客户端修改。

消费者限定本人资源；商户订单归属在建单时由购买意图、报价和登记商品固化；审核者只读明确分配的周期及脱敏证据。Cookie 写请求保留来源检查，页面按钮显隐不代替后端授权。

阅读：[session.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/auth/session.ts) · [guards.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/auth/guards.ts) · [商户领域](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/merchant-consumer.ts) · [审核接口](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/routes/budget-review.ts)

## 6. 验证范围

原仓库包含资金引擎、预算、意图、Agent、任务恢复与支付适配测试，以及小程序页面脚本回归。仓库文档中的历史结果各有提交、环境与范围；不能直接合并为本次版本已通过的统一结论。

本展示整理只核对源码、文档与链接，不重新运行应用、数据库迁移、测试或外部渠道交易。当前外部待验收项见 [演示指南](demo-guide.md)。
