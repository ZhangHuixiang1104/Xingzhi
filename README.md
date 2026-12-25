<div align="center">

# 行止 · Xingzhi

**看懂收支，安排近期资金，在变化发生时调整计划**

微信小程序 / H5 · Vue 3 · TypeScript · Fastify · PostgreSQL · AI Agent

[公开源码](https://github.com/ZhangHuixiang1104/Gonghang) · [H5 在线演示](https://82.157.170.233/xingzhi/) · [实测结果](#在线体验与实测结果) · [界面设计参考](#界面设计参考) · [业务闭环](#业务闭环) · [工程亮点](#工程亮点) · [技术架构](#技术架构) · [代码导航](docs/code-map.md)

</div>

## 项目介绍

行止是面向实习与初入职场青年用户的近期资金规划应用，将账户资金、已发生收支、必要支出、保留目标和消费计划放到同一条业务链中：先理解当前收支，再查看未来日期的资金影响，最后在收入、支出或计划变化后重新评估安排。

消费者端使用 **Taro + Vue 3 + TypeScript**，同一套业务源码构建微信小程序和 H5；后端采用 **Fastify + PostgreSQL**，提供资金计算、预算管理、订单与任务恢复；独立 Vue 网页承载商户处理与审核查看。AI 通过受控业务工具读取事实、解释资金情况和保存待确认草稿，正式计划与交易仍由用户确认。

**[公开应用源码：ZhangHuixiang1104/Gonghang](https://github.com/ZhangHuixiang1104/Gonghang)**，包含消费者端、商户 / 审核网页、服务端、Worker、共享契约和测试；Fork 自团队协作仓库，保留提交历史和全部分支。

本仓库作为团队协作项目的个人作品集入口，整理产品、设计与工程实现，代码导航直接链接到上述个人 Fork。项目提供本地开发环境及独立的消费者 H5 公网演示，资金与交易使用 Demo / 模拟数据；真实银行接入、生产支付及完整微信设备验收不属于已完成能力。

| 产品入口 | 可以完成什么 |
| --- | --- |
| 首页 | 查看主账户、资金依据时间、未来 30 日趋势、最低余额日期和待办 |
| 计划 | 管理自然月预算、必要支出、保留目标和可调项目，比较修改前后影响 |
| 账目 | 按月查看已入账收支、退款和分类，单独记录手动消费 |
| AI 助手 | 携带预算或月份上下文提问，理解最低日原因、整理需求与规划草稿 |
| 我的 | 账户授权状态、主账户与应用内提醒偏好、演示环境信息 |
| 商户与审核工作台 | 商户处理所属订单和取消退款；审核者查看获配周期与脱敏证据 |

## 在线体验与实测结果

[**打开 H5 演示**](https://82.157.170.233/xingzhi/) · [消费者演示账号、测试方法与完整验收记录](https://github.com/ZhangHuixiang1104/Gonghang/blob/main/xingzhi/doc/09-public-demo-and-evaluation.md)

2026-12-23 的部署记录确认了 HTTPS、浏览器登录、未登录拦截、资金与预算接口、真实文字模型请求及静态资源加载。公网入口为独立消费者演示环境，资金与交易均为 Demo / Simulation，不代表真实银行账户或正式支付。

| 工程场景 | 隔离实测结果 |
| --- | --- |
| 幂等确认与事务一致性 | 32 并发同键确认 × 3 轮，每轮仅生成 1 笔订单；付款任务准备每轮仅生成 1 个操作及其任务 |
| 异步调度与故障恢复 | 32 个领取者竞争，每轮仅 1 个成功领取；三轮均完成租约到期接管，并拒绝旧执行者写回及已完成任务重放 |
| Agent 工具与事实约束 | 32/32 轮真实 Agent 运行完成，8/8 次待确认草稿保留明确字段及待补信息，未新增订单或支付操作 |
| 基础规则与数据库集成 | 19 项基础规则检查全部通过；数据库集成首轮 70/72 通过，补齐本地沙箱占位配置后重跑相关 Worker 文件 44/44 通过（重跑子集，不重复累计） |

评测于 2026-12-22 在冻结源码的隔离环境中执行，使用合成资金事实及模拟渠道，Agent 调用真实云端文字模型。运行完成不等于回答准确率，并发正确性验证不代表公网 QPS 或生产吞吐上限。测试范围、失败原因与限制见[完整实测记录](https://github.com/ZhangHuixiang1104/Gonghang/blob/main/xingzhi/doc/09-public-demo-and-evaluation.md)。

## 界面设计参考

以下为原协作仓库中的 **UI 设计稿**，用于说明首页、计划和 AI 入口的视觉方向。图中文字、金额与曲线属于设计示例，不是运行截图、模型效果或已完成验收的证明。实际页面实现与当前验收范围见 [演示说明](docs/demo-guide.md)。

<table>
  <tr>
    <th>首页 · 资金概览</th>
    <th>计划 · 近期安排</th>
    <th>AI · 需求与草稿</th>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/ZhangHuixiang1104/Gonghang/26fafed6e40f6e4be2235237ea91c2e65e8eba06/%E5%89%8D%E7%AB%AF%E8%AE%BE%E8%AE%A1%E8%8D%89%E5%9B%BE/%E8%A1%8C%E6%AD%A2%E9%A6%96%E9%A1%B5UI%E8%AE%BE%E8%AE%A1-v1.png" width="260" alt="行止首页 UI 设计参考稿"></td>
    <td><img src="https://raw.githubusercontent.com/ZhangHuixiang1104/Gonghang/26fafed6e40f6e4be2235237ea91c2e65e8eba06/%E5%89%8D%E7%AB%AF%E8%AE%BE%E8%AE%A1%E8%8D%89%E5%9B%BE/%E8%A1%8C%E6%AD%A2%E8%AE%A1%E5%88%92UI%E8%AE%BE%E8%AE%A1-v1.png" width="260" alt="行止计划页 UI 设计参考稿"></td>
    <td><img src="https://raw.githubusercontent.com/ZhangHuixiang1104/Gonghang/26fafed6e40f6e4be2235237ea91c2e65e8eba06/%E5%89%8D%E7%AB%AF%E8%AE%BE%E8%AE%A1%E8%8D%89%E5%9B%BE/%E8%A1%8C%E6%AD%A2AIUI%E8%AE%BE%E8%AE%A1-v1.png" width="260" alt="行止 AI 页 UI 设计参考稿"></td>
  </tr>
</table>

[查看原始设计素材](https://github.com/ZhangHuixiang1104/Gonghang/tree/26fafed6e40f6e4be2235237ea91c2e65e8eba06/%E5%89%8D%E7%AB%AF%E8%AE%BE%E8%AE%A1%E8%8D%89%E5%9B%BE)。设计稿由原项目协作材料提供，本展示仓库不另行声明独立设计署名。

## 业务闭环

```mermaid
flowchart TD
    A["账户快照与已入账流水"] --> C["服务端资金计算"]
    B["月度预算与近期安排"] --> C
    C --> D["日期趋势、最低余额与缺口"]
    C --> E["AI 工具读取与解释"]
    E --> F["规划草稿"]
    F --> G["用户预览与确认"]
    G --> B
    D --> H{"计划发生变化"}
    H --> I["比较调整前后影响"]
    I --> G
    G --> J["可选消费场景：报价与购买意图"]
    J --> K["确认建单与支付交接"]
    K --> L["Worker 处理、查询与售后"]
    L --> A
```

账户现金、预计收入、订单承诺、渠道退款与账户到账分别保存。资金计算使用整数分，按日期处理安排；预计工资不计入当前确认现金，缺少依据的日期保留未知。交易更新只有形成相应的受信资金事实后，才进入账户侧核算。

[完整业务流程](docs/business-flow.md)

## AI 如何参与

消费者 Agent 基于 `pi-agent-core / pi-ai` 接入 DeepSeek API，使用独立工具白名单：

| 工具 | 职责 |
| --- | --- |
| `read_budget_basis` | 读取本人预算、最低余额原因、未知原因或可调项目的独立影响 |
| `read_month_ledger_summary` | 读取本人绑定账户、所选自然月的已入账汇总，不提供逐笔流水 |
| `search_offers` | 查询预先登记的商品，返回候选事实 |
| `save_planning_draft` | 保存经过结构校验的待确认草稿，保留缺失字段与建议来源 |

运行过程持久化状态与产物，并限制模型、工具调用次数。资金解释以服务端计算和成功工具结果为依据；模型回答中的金额、日期会与工具事实进行匹配校验，不匹配时回退到事实模板。该校验提供输出约束，不代表完整语义正确性保证。

草稿可在之后继续查看、补充和预览，正式加入计划仍需逐项确认。消费者 Agent 工具不包含付款、建单、取消或退款执行。

阅读：[Agent 运行层](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/consumer-agent-runtime.ts) · [四个业务工具](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/consumer-planning-tools.ts) · [输出约束](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/apps/server/src/domain/consumer-agent-response.ts)

## 工程亮点

| 业务问题 | 实现方案 | 工程价值 |
| --- | --- | --- |
| 总余额无法解释某一天的缺口 | 自然月模型结合逐日现金流，输出最低余额、日期、影响事件与未知范围 | 规划结论可追溯到具体日期与事实 |
| 预测与实际容易重复扣款 | 区分快照、已入账流水、未发生计划与订单承诺；金额统一使用整数分 | 统一首页、计划预览与购买评估的资金口径 |
| 模型可能补写金额或扩大权限 | 工具白名单、Zod 校验、草稿与确认分离、金额日期匹配及事实模板回退 | 将 AI 建议接入已有业务约束 |
| 用户重试或使用过时确认 | 幂等结果记录、事务级 advisory lock、请求参数比对、预算与资金版本复核 | 防止重复写入和过期确认执行 |
| 支付或退款处理中断 | 数据库任务表、`SKIP LOCKED`、60 秒租约、租约版本与原业务号复核 | 支持任务重新领取并限制失效执行者写入 |
| 多角色访问同一业务链 | 本人资源校验、固化订单商户归属、审核范围与脱敏证据导出 | 消费者、商户和审核者沿同一事实核对 |

[关键工程设计](docs/engineering.md)

## 技术架构

```mermaid
flowchart TB
    U["Taro / Vue 3：小程序与 H5"] --> API["Fastify API：会话、校验与领域服务"]
    M["Vue 3：商户 / 审核工作台"] --> API
    API --> DB[("PostgreSQL：事实、预算、订单与任务")]
    API --> F["确定性资金与预算计算"]
    API --> AG["消费者 Agent：受控工具"]
    AG --> L["DeepSeek API"]
    AG --> F
    DB --> W["独立 Worker：租约领取与恢复"]
    W --> P["Simulation / 支付宝 Sandbox 适配"]
    W --> DB
```

| 层次 | 技术与职责 |
| --- | --- |
| 消费者端 | Taro 4、Vue 3、TypeScript、Sass；微信小程序与 H5 |
| 商户 / 审核网页 | Vue 3、Vite、TypeScript |
| API 与契约 | Node.js、Fastify 5、Zod、共享 TypeScript 类型 |
| 数据与一致性 | PostgreSQL、pg、事务、行锁、advisory lock、版本检查、幂等记录 |
| AI | pi-agent-core、pi-ai、DeepSeek API、工具调用、结构化草稿与事实解释 |
| 身份与授权 | 服务端持久化会话；H5 Cookie / 小程序 Bearer；角色与对象归属校验 |
| 异步与渠道 | 独立 Worker、持久化任务、租约版本、支付宝 SDK、Simulation |
| 工程验证 | pnpm workspace、TypeScript / vue-tsc、Node.js test runner、SQL 迁移 |

## 演示与阅读

当前展示提供项目材料、源码导航及[消费者 H5 在线演示](https://82.157.170.233/xingzhi/)。演示账号和 2026-12-23 公网验收记录见[公开源码仓库的实测文档](https://github.com/ZhangHuixiang1104/Gonghang/blob/main/xingzhi/doc/09-public-demo-and-evaluation.md)。原协作仓库保留本地启动脚本；微信真机与支付宝 Sandbox 完整链路仍需独立验收。

- [业务流程](docs/business-flow.md)：从资金事实、预算和 AI 草稿到变更评估与消费扩展。
- [工程设计](docs/engineering.md)：现金流、幂等、并发、租约与多角色权限。
- [演示指南与验证范围](docs/demo-guide.md)：本地启动入口、推荐演示顺序及当前边界。
- [代码导航](docs/code-map.md)：按业务问题定位原协作仓库源码。

## 协作与来源

公开源码：[ZhangHuixiang1104/Gonghang](https://github.com/ZhangHuixiang1104/Gonghang)。上游协作仓库：[2116657276/Gonghang](https://github.com/2116657276/Gonghang)。原展示材料基于 [`26fafed`](https://github.com/ZhangHuixiang1104/Gonghang/commit/26fafed6e40f6e4be2235237ea91c2e65e8eba06) 整理，历史设计素材和原代码示例仍固定到该版本；本次同步补充 [2026-12-22/23 公网演示与工程验证记录](https://github.com/ZhangHuixiang1104/Gonghang/blob/main/xingzhi/doc/09-public-demo-and-evaluation.md)，不修改协作源码。

这是团队协作项目的个人展示材料，描述的是项目整体能力，不将全部实现归为个人独立完成。应用源码由个人 Fork 提供，本展示仓库整理说明与设计材料，不包含业务数据库或私有配置；具体个人分工以实际参与记录为准。
