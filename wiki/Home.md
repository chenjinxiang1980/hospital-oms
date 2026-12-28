# 医院信息科运维管理系统 · Wiki

> 本 Wiki 已发布到 GitHub / Gitee Wiki；仓库内 `wiki/` 目录是唯一源文件，改完需要重新推送。
> 仓库名 `hospital-oms`，按闭源原则仅发布 README、Wiki 与发布说明，源码不对外公开；镜像仓库为 `hospital-oms` / `hospital-oms-worker`，本地镜像 tag（`mlps-oms:1.6.1` 等）与容器名沿用 `mlps-oms` 技术标识。

## 快速导航

- [安装](Installation)
- [升级](Upgrade)
- [回滚](Rollback)
- [配置项](Configuration)
- [模块说明](Modules)
- [权限矩阵](Permissions)
- [常见问题](FAQ)
- [评分与剧本口径](Scoring-and-Scenarios)
- [备份与恢复](Backup-and-Restore)

## 演示视频

医院信息科运维管理系统演示视频（早期版本录制，录制时系统名为 mlps-oms）：[https://www.bilibili.com/video/BV1Gn1NzPEm2/](https://www.bilibili.com/video/BV1Gn1NzPEm2/)

画面使用内置演示数据，不含真实账号、真实单位与内网地址。

## 系统定位

医院信息科运维管理系统（hospital-oms，镜像仓库 `hospital-oms` / `hospital-oms-worker`，曾用名「网络安全等级保护（等保）运维管理系统」）是面向医院信息科的一体化日常运维管理平台，覆盖**等保合规**（定级备案、测评整改）、**工单与绩效**、**安全设备告警**（雷池 WAF、深信服 SIP/SIP-Logger 接入与聚合）、**漏洞与渗透**、**网络与边界**、**资产与供应商**、**预算及采购**、**项目全流程管理**（需求→调研→立项→采购→到货→验收→付款→质保→后评价与档案）、**应急演练**、**制度表单**（JL-3 系列 33 张表单引擎）、**知识库与 AI 助手**（混合检索、SSE 流式问答、实时只读查询、工单/告警 AI 辅助）、值班排班、印章用印、报表导出、本系统审计与应急代行等模块。应急演练子系统作为子模块保留（登录后经"进入应急演练"按身份切换进入）。后端为 Go 单体服务（约 900 条路由注册），数据库为 MySQL 8.0，前端为静态页面，由服务端直接托管；旁路运行独立漏洞扫描容器 `vuln-scan-worker`（nuclei 3.11.1）；AI 助手由外部 Ollama / OpenAI 兼容模型服务提供，本系统不内置模型。

当前版本：**1.6.1**，当前仅支持 **1.6.0 / 1.6.1**（最低支持版本 **1.6.0**）。版本号唯一来源是后端 `version.Version`（构建时由仓库根目录 `VERSION` 注入），`/api/health` 对外提供权威版本。迁移链当前共 **210 个版本**（`migrations/` 296 个文件 = 210 up + 86 down），末条 `0275_pm_budget_adjust`；1.6.0 与 1.6.1 均无新增迁移。升级清单 `deploy/upgrade/manifest.json` 仅保留 **1.6.0 与 1.6.1**，并声明 `min_supported_version=1.6.0`；镜像 `hospital-oms:1.6.0`、`hospital-oms:1.6.1` 与 worker `hospital-oms-worker:1.0.37` 已推送 GHCR / 华为云 SWR。

当前支持版本演进：

- **1.6.0**：全系统对外名称统一为「医院信息科运维管理系统」，覆盖登录页、浏览器标题、首页与侧栏品牌、页脚、后端品牌默认值与导出文案、部署 compose / 部署说明、README/wiki/docs；安装目录示例统一按 `/opt/hospital-oms`，镜像仓库统一为 `hospital-oms` / `hospital-oms-worker`；技术标识（数据库名 `drill_system`、表前缀 `gp_`、接口前缀 `/api/mlps`、本地镜像 tag 与容器名 `mlps-oms-*`）保持不变；无新增迁移（`schema_migrations` 共 210 条），无业务逻辑与导航结构变更。
- **1.6.1**：四项缺陷修复与功能增强——安全设备告警明细页新增批量导出 Excel（固定 8 列、上限 50000 行、写审计）；修复工单号唯一索引 1062（内部建单、外部上报、安全设备告警三条路径统一改为「进程内唯一临时号 INSERT + 同事务按主键回写正式编号」，对 1062/1213/1205 有限重试，SIP 运行状态错误改为可读中文）；安全设备告警转工单描述前置【告警信息】区块（8 项字段、缺失显示「—」，批量转单取聚合最早/最晚时间）；值班排班导入仅平台管理员（`platformadmin`）可操作；无新增迁移（沿用 `0275_pm_budget_adjust`），worker 无变更。

> 历史版本（1.5.9 及更早）不再提供镜像、安装包与自动升级清单，仅 `deploy/upgrade/archive/manifest-legacy-1.0.8.json` 作为历史归档供追溯。

运行环境：**优先 openEuler 24.03 LTS-SP1**（已在实机验证）；**统信 UOS Server 20** 为兼容可选项（同为 dnf 系，Docker 引擎需按现场仓库或离线 RPM 提供）。安装目录统一按 `/opt/hospital-oms` 规划。

## 获取帮助的顺序

1. 先看本 Wiki 的 [常见问题](FAQ)；
2. 再看 `docs/` 下对应主题文档（随交付提供）；
3. 仍未解决时，附上 `docker compose ps`、`docker logs <项目名>-app`（默认 `mlps-oms-app`）的关键片段与版本号反馈。
