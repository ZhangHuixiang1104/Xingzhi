# 行止：业务流程

[返回项目首页](../README.md)

## 1. 先建立资金事实

消费者会话绑定用户身份；后端只返回本人有权访问的账户、余额快照、已入账流水与未来义务。每类信息保留来源、时间和状态。

手动消费保存在独立表，标记为用户输入，可进入账目页统计，但不修改银行 / Demo 余额、资金版本或现金流预测。预计收入、信用额度、待到账退款也不会直接成为当前现金。

入口：[finance-accounts.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/routes/finance-accounts.ts) · [finance-facts.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/finance-facts.ts)

## 2. 安排自然月预算

`budget_periods` 保存自然月周期、主账户和保留目标，`budget_items` 保存必要支出、预计收入及可调安排。未来 30 日是基于账户与相关周期派生的视图。

后端按日期处理未发生支出、还款义务和订单承诺，返回逐日现金、最低余额及日期、保留目标余量、缺口与未知原因。预计收入另有条件情景，不能当作已确认现金进行购买准入。

新增、编辑、取消前可预览影响；用户确认时，后端再检查当前版本。普通非订单计划按上海日期独立判断完成，界面完成状态不等于已经实际消费。

入口：[budget-periods.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/budget-periods.ts) · [budget-cashflow.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/budget-cashflow.ts)

## 3. 用 AI 理解和整理需求

首页最低余额日、计划或账目月份可以作为提问上下文；页面先预填问题，由用户点击发送。

Agent 根据问题读取本人预算或所选月份汇总，必要时查询登记商品。保存草稿时，明确区分用户提供字段、模型建议和待补充字段；没有明确提供的日期、金额、优先级不得擅自变为已确认信息。

草稿持久化后可以继续查看。用户补充信息、选择本人周期并重新预览影响，再逐项进入正式计划确认。保存、采纳草稿本身不自动建单或付款。

入口：[consumer-agent-runtime.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/consumer-agent-runtime.ts) · [planning-drafts.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/routes/planning-drafts.ts)

## 4. 情况变化后重新评估

新增必要支出，或编辑已有金额、日期时，复用同一资金引擎比较变更前后的最低余额、缺口和受影响项目。

尚未承诺的项目可按规则修改或取消；已建立意图、订单的项目进入其原生命周期。用户确认后才执行调整，预览不产生交易授权。

普通流水与计划的新增关联入口已停用，当前仅保留历史关联查询与解除，不将其展示成可新增功能。

入口：[budget-adjustments.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/budget-adjustments.ts) · [budget-ledger-links.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/routes/budget-ledger-links.ts)

## 5. 可选扩展：消费与售后

登记商品分为展示型和可执行型。可执行商品取得正式报价后，经过资金评估、购买意图与用户确认，才进入订单；建单、打开收银台与付款成功分别记录。

最终确认重新检查本人账户、预算、资金、报价、授权和既有订单。原估价被正式报价替换时只计算差额，避免重复占用。

取消与退款沿原订单处理。未付款时是关单；已付款时按规则提交取消或退款。渠道退款成功与账户已到账分开保存，未知结果先复核原业务号。商户只能处理所属商品订单，审核者只读获配周期的脱敏证据。

入口：[purchase-commit.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/purchase-commit.ts) · [consumer-aftercare.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/consumer-aftercare.ts) · [worker-runtime.ts](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/worker-runtime.ts)

## 6. 当前环境

Demo 账户、Simulation 和支付宝 Sandbox 分别标明来源。当前没有可以据此宣称的真实银行生产接入或生产支付闭环。

[原业务规则](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/doc/02-business-rules.md) · [原产品说明](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/doc/01-product.md)
