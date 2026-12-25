# 行止：演示指南与当前状态

[返回项目首页](../README.md)

## 公网 H5 演示

[打开行止 H5](https://82.157.170.233/xingzhi/) · [消费者演示账号与完整实测记录](https://github.com/ZhangHuixiang1104/Gonghang/blob/main/xingzhi/doc/09-public-demo-and-evaluation.md)

根据 2026-12-23 的公网验收记录，消费者 H5 已完成 HTTPS、登录、未登录拦截、预算与现金流读取及真实模型调用的验证。公开账号仅为消费者；使用 Demo 资金与模拟交易，正式支付、真实银行接入和完整微信真机验收不在该记录范围。演示时优先体验资金概览、预算预览和 Agent 解释与草稿，不需要触发交易扩展。

## 推荐演示顺序

1. 登录并查看首页账户来源、快照时间、当前现金与最低余额日期。
2. 进入账目，按月核对收支、退款和分类；说明手动消费的独立来源。
3. 新增或编辑近期计划，查看变更前后日期、最低余额和缺口。
4. 从最低余额日进入 AI，发送预填问题，对照页面核查工具解释。
5. 整理一个生活目标为草稿，查看缺失字段、补充并预览，由用户逐项确认。
6. 增加必要支出并重新评估，展示可调整项目及用户确认。
7. 若演示交易扩展，另以同一订单核对支付、取消、退款、商户处理和审核证据。

纯财务主线可独立演示；包含交易时，另行核对对应环境和跨角色结果。

## 当前状态

| 项目 | 可以确认的范围 |
| --- | --- |
| 源码 | 原协作仓库包含小程序 / H5、商户 / 审核网页、服务端、Worker 与共享契约 |
| 设计图片 | 本仓库首页展示原始 UI 设计稿，尚未替换为对应版本的运行截图 |
| 本地验证 | 原仓库记录了分阶段类型检查、构建、服务端定向回归、H5 与真实模型验证；结果仅适用于所记录范围 |
| 微信与真机 | 当前开发文档仍列为完整主线待验收，不据构建产物声称已经通过 |
| 支付宝 Sandbox | 适配代码存在，连续付款、查单、取消退款与退款查单仍需独立外部验收 |
| 银行 / 生产 | 没有可据此宣称的真实银行接入或生产支付完成状态 |
| 在线入口 | [消费者 H5 演示](https://82.157.170.233/xingzhi/)；[2026-12-23 公网验收记录](https://github.com/ZhangHuixiang1104/Gonghang/blob/main/xingzhi/doc/09-public-demo-and-evaluation.md) |
| 工程评测 | [2026-12-22 隔离实测](https://github.com/ZhangHuixiang1104/Gonghang/blob/main/xingzhi/doc/09-public-demo-and-evaluation.md)：32 轮真实 Agent、32 并发确认 × 3 轮、租约接管与重复写入验证；不代表回答准确率或生产吞吐量 |
| 本次整理 | 同步已有公开部署及测试记录；未修改应用源码、数据库或部署配置，未重新执行模型及并发测试 |

原文档部分历史段落与后续更新存在差异：例如普通流水新增关联已停用、手动消费已加入独立表。本展示按当前规则和代码说明这些能力，避免复制旧功能清单。

## 本地运行入口

应用源码位于 [个人 Fork：ZhangHuixiang1104/Gonghang](https://github.com/ZhangHuixiang1104/Gonghang)，保留上游提交历史。本展示仓库提供项目材料，运行时请克隆上述源码仓库。

原仓库环境为 Node.js 22、pnpm 11 与 PostgreSQL。先阅读 [启动说明](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/README.md)，准备本机私有配置后，在原仓库根目录执行：

```powershell
pnpm install --frozen-lockfile
.\start-xingzhi.ps1 -Restart -NoBrowser
```

默认入口：

| 服务 | 本机地址 |
| --- | --- |
| 消费者 H5 | http://localhost:5173 |
| 商户 / 审核工作台 | http://localhost:5174 |
| 后端健康检查 | http://localhost:8877/api/health |

使用隔离 Demo 数据库和 Simulation。通用 seed 会重置部分测试账号状态，仅能按原文档用于首次初始化的全新隔离环境；不得对已有共享演示库重复执行。模型密钥、登录信息和小程序本机配置通过私下配置提供。

## 验证命令入口

以下在准备好数据库与依赖的原仓库中运行，本次展示整理未执行：

```powershell
pnpm typecheck
pnpm test:targeted
pnpm test:pages
pnpm test:device
pnpm build:miniapp:h5
pnpm build:miniapp:weapp
pnpm build
```

小程序页面脚本不等于实际 UI 渲染和真机验收。原仓库的通用 build 不替代小程序 H5 / 微信构建。

[当前开发状态](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/doc/04-development.md) · [逐轮验证记录](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/doc/06-verification-log.md) · [完整验收步骤](https://github.com/ZhangHuixiang1104/Gonghang/blob/26fafed6e40f6e4be2235237ea91c2e65e8eba06/xingzhi/doc/05-acceptance-and-demo.md)
