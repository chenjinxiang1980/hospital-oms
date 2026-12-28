# hospital-oms 医院信息科运维管理系统

![版本](https://img.shields.io/badge/Version-1.6.1-blue) ![Go](https://img.shields.io/badge/Go-1.27-00ADD8) ![License](https://img.shields.io/badge/License-MIT-green)

医院信息科运维管理系统（hospital-oms，镜像仓库 `hospital-oms` / `hospital-oms-worker`，本地镜像 tag 与容器名沿用 `mlps-oms` 技术标识；前身为"网络安全等级保护运维管理系统"/"应急演练系统"），是面向医院信息科的**一体化日常运维管理平台**，采用"**一库两壳**"形态：

- **信息科运维主系统**：覆盖等保合规（定级备案、测评整改）、工单与绩效、安全设备告警、漏洞与渗透、网络与边界、资产与供应商、预算及采购、项目全流程管理、值班排班、制度表单、印章用印、报表导出、本系统审计、应急代行、运维知识库与 AI 助手等全流程运维业务；
- **内嵌应急演练子系统**：完整的应急演练组织、执行、评分、取证、复盘与大屏展示能力，通过登录后的"进入应急演练"入口按身份切换进入，演练记录表单（JL-3-28/29/30）已回挂主系统表单引擎；
- **AI 智能助手**：任意页面 `Ctrl+K` 全局入口，混合检索（知识库词条 + 已闭环工单）结合外部模型问答，支持 SSE 流式回答、多轮追问、引用跳转、实时数据只读查询（按 RBAC 与数据范围裁剪并写审计）、工单 AI 处置助手与告警 AI 解读；模型由外部 Ollama / OpenAI 兼容服务提供，本系统不内置模型。

> **闭源说明**：本仓库仅发布 README、Wiki 与发布说明，源码与部署脚本不对外公开；镜像从 GHCR / 华为云 SWR 获取。镜像仓库已统一为 `hospital-oms` / `hospital-oms-worker`；技术标识（数据库名 `drill_system`、表前缀 `gp_`、接口前缀 `/api/mlps`、本地镜像 tag `mlps-oms:1.6.1`、容器名 `mlps-oms-app` 等）保持不变，避免影响现网。

## 技术架构

```
┌─────────────────────────────────────────────────────────┐
│  前端（纯静态，无构建，打进镜像）                          │
│  mlps-shell.js  主系统 App Shell（服务端菜单/权限位）      │
│  mlps-pages.js + mlps-*.js  信息科运维主系统页面族         │
│  mlps-home-dashboard.js  首页功能总览（16 个功能分区）     │
│  app.js + api.js  演练子系统外壳（内嵌）                  │
└────────────────────────┬────────────────────────────────┘
                         │ REST /api/*（JWT + RBAC）
┌────────────────────────┴────────────────────────────────┐
│  后端 Go 1.27 + Gin（单体，约 900 条路由注册）             │
│  internal/router   路由与全局中间件（CSP/HSTS/限流/审计） │
│  internal/mlps     主系统业务（工单/预算采购/项目全流程/   │
│                    资产/漏洞/事件/网络/表单/印章/WAF/SIP/  │
│                    值班/AI 助手…）                         │
│  internal/auth     JWT/会话/scrypt/模块权限矩阵           │
│  internal/authz    统一授权灰度（code/shadow/table）      │
│  internal/audit    防篡改审计（哈希链+Syslog+周期报告）   │
│  internal/netacl   基于真实 TCP 对端的 IP/CIDR 白名单     │
├─────────────────────────────────────────────────────────┤
│  MySQL 8.0（210 个迁移版本 / 296 个 SQL 文件，末条 0275） │
└─────────────────────────────────────────────────────────┘
   旁路组件：vuln-scan-worker 扫描容器（nuclei 3.11.1）
   外部接入：雷池 WAF API 轮询、深信服 SIP Syslog（UDP/TCP:514）、
             SIP-Logger 日志审计拉取、Ollama / OpenAI 兼容模型服务
```

**技术栈**：Go 1.27 / Gin / MySQL 8.0 / 原生 JavaScript（无前端构建） / Docker Compose

## 功能模块

### 首页总览
- **系统首页**（`mlps-home.html` + `mlps-home-dashboard.js`）：按等保、工单、告警、漏洞、网络、资产、预算采购、项目全流程、应急演练、知识库与 AI 等 16 个功能分区展示现状，复用现有只读接口并按权限裁剪；登录后默认进入首页。

### 等保合规
- **定级对象管理**：系统定级、定级报告与备案表（表一~表六）生成
- **备案管理**：备案申请、备案材料上传、备案状态跟踪
- **测评管理**：测评项目、测评问题清单、代评估与整改闭环

### 资产与供应链
- **资产台账**：设备/系统资产登记、分类管理、凭据管理（凭据明文查看按部门控制，仅计算机信息中心）
- **供应商管理**：供应商档案、联系人、合同、供应商人员与评价
- **存储介质管理**、外来人员进机房审批（JL-3-04 系列）

### 漏洞与渗透
- **漏洞扫描**：扫描任务、扫描目标、扫描授权、扫描调度、独立扫描容器（nuclei 3.11.1）
- **漏洞台账**：漏洞登记、复扫、SLA 策略、扫描器状态
- **整改工单**：漏洞转整改工单闭环

### 安全事件与安全设备告警
- **事件台账**：安全事件登记、处置进度、关联资产、升级、SLA
- **对外报送**：事件对外上报、处置反馈单（incident_report 模块）
- **事件统计**：多维统计分析
- **安全设备接入**：雷池 WAF API 轮询（默认 5 分钟）、深信服 SIP Syslog（UDP/TCP 常驻监听，默认 :514，只信任报文源地址 + CIDR 白名单）、SIP-Logger 日志审计登录拉取 + Token 续期
- **安全设备告警**：IP 索引去重聚合、处置状态筛选、批量转工单、批量加白（观察白名单）、告警 AI 解读与工单草稿确认

### 网络与边界
- **网络对象台账**：设备、VLAN、安全域、子网
- **拓扑管理**：拓扑图（节点/链路/版本）
- **策略变更**：变更工单、审批、执行、核验、事件
- **策略核查**与**远程接入**：接入申请、会话记录调取

### 预算及采购
- **预算管理**：预算编制（预算理由必填）、预算科室字典、预算看板、明细数量、按一级/二级分类汇总导出
- **预算调整**：直接调增调减并记录金额、笔数、原因、操作人与历史，状态按累计净额显示调增/调减
- **采购全流程管理**：需求工单 → 市场调研 → 立项 → 采购协同（采购办专用入口）→ 到货 → 验收 → 付款 → 质保预警

### 项目全流程管理（PM 全生命周期）
- **项目全流程管理**统一入口（`mlps-pm-lc-hub.html`）：建设项目台账、项目详情、报批台账、档案库、质保运维、提醒中心、后评价与供应商绩效、验收付款台账、项目协同视图（采购办/财务/供应商）、供应商只读 token 页
- 覆盖需求、调研、立项、采购、合同、到货、验收、付款、质保、运维移交、后评价与档案续期/销毁全流程；定时调度生成站内提醒并去重

### 工单中心
- **运维工单**：台账、流转、附件（支持压缩上传）、SQL 附件、协作者长文本、排序与筛选、AI 处置助手（建议/相似工单/处置草稿，仅填入表单不直接改单）
- **问题分类**：分类字典维护、使用次数统计与下拉按次数倒序（新建 +1、软删除 -1、安全设备告警自动建单 +1）
- **外部上报**：`ticket-report.html` 外部终端免登录上报（token 鉴权 + 截屏），可 iframe 嵌入；外部上报页按报单电脑 IP 列出待确认/待评价工单
- **工作量与绩效**：绩效核算、手工调整、暂停计时口径、排序筛选
- **值班排班**：排班、班次、节假日、按班派单

### 运维知识库与 AI 助手
- **知识库**：海量内置语料、词条检索、自建词条、审核入库（itlead 唯一审批岗）、分类管理、附件、知识治理看板
- **AI 助手**：模型接入层（Ollama / OpenAI 兼容）、混合 RAG（已发布词条 + 已闭环工单，关键词 + 向量 RRF 融合）、SSE 流式回答、长会话上下文压缩、实时数据只读查询、RBAC 与数据范围过滤、凭据/密钥/手机号脱敏、问答会话与引用落库；模型不可用时自动降级为关键词检索
- **配置**：系统设置 → AI 助手配置（模型地址/模型名/超时/并发/开关/检索参数），仅平台管理员与计算机信息中心负责人可改并写审计

### 制度表单引擎
- JL-3-01～34 制度表单族、表单定义/版本/菜单库表驱动、连续签署提示、角色身份、步骤角色映射、签名与用印、填报记录与漏填统计

### 印章与用印
- 印章档案、用印申请、PDF/OFD 盖章（口令保护）、签名图片管理

### 报表与导出
- 报表统计、导出任务（`gp_export_job`）、Word/PDF/OFD/XLSX 导出、校验码回查、各业务大屏

### 系统设置
- **统一入口**（`mlps-settings-hub.html`，仅平台管理员可见）：角色授权矩阵、数据分类分级台账、表单角色使用权限、工单绩效规则、AI 助手配置、安全设备接入、工单问题分类、业务系统设备对应、印章管理、知识库分类、预算基础设置、值班排班、通知与备份

### 系统治理
- **本系统审计**：防篡改审计日志（哈希链、只追加、默认不自动清理）、审计异常告警与周期报告（auditor 专属页面）
- **应急代行**：平台管理员封存 + 限时 break-glass 授权（重验口令、填事由、默认 30 分钟、留审计、事后复核）
- **三权分立**：平台管理员/系统管理员/审计管理员相互制衡
- **统一授权灰度**（`sys_role_permission`，可切换表驱动模式）
- **备份恢复**：AES-256-GCM 加密备份、恢复第二复核人
- **登录安全**：验证码、失败锁定、初始口令一次性打印

### 应急演练子系统（内嵌）
- 演练项目、场景剧本库、脚本节点、角色工作台、导调中心、态势总看板、监视大屏、时序回放、复盘评估、台账统计、取证归档、演练报告、预案知识库
- 演练记录表单 JL-3-28/29/30 走主系统表单引擎；旧版 `gp.html`/`dictionary.html` 已下线为占位跳转

## 目录结构

```
hospital-oms/                # 仓库名；镜像仓库 hospital-oms，本地 tag/容器名沿用 mlps-oms
├── server/                  # 后端 Go 源码
│   ├── main.go              # 服务入口（配置→DB→授权→路由→后台任务群）
│   ├── internal/
│   │   ├── router/          # 路由组装与全局中间件（约 900 条路由注册）
│   │   ├── mlps/            # 主系统业务模块（扁平文件 + forms/ 定义）
│   │   ├── auth/            # JWT/会话/密码策略/模块权限矩阵
│   │   ├── authz/           # 统一授权灰度（code/shadow/table 三模式）
│   │   ├── audit/           # 防篡改审计（哈希链）与治理洞察
│   │   ├── handler/         # HTTP 处理器（认证/系统/备份/演练/上传）
│   │   ├── middleware/      # 安全头/CSP/限流/上传校验/日期兜底
│   │   ├── netacl/          # IP/CIDR 白名单（基于真实 TCP 对端）
│   │   ├── config/          # 环境变量 + .env 加载
│   │   ├── db/              # MySQL 连接封装
│   │   ├── util/            # JSON 响应与工具函数
│   │   └── version/         # 全系统唯一版本号（ldflags 注入）
│   └── cmd/                 # 工具入口（migrate/seed/upgrade/vuln-scan-worker/
│                            #   sip-poll-once/verify_* 等）
├── public/                  # 前端静态资源（打进镜像）
│   ├── mlps-shell.js        # 主系统 App Shell（令牌/菜单/权限位/通用组件）
│   ├── mlps-pages.js        # 主系统页面渲染与全站字典
│   ├── mlps-home-dashboard.js  # 首页功能总览（16 个分区）
│   ├── mlps-*.js / *.html   # 各业务页面族
│   ├── app.js / api.js      # 演练子系统外壳与 API 客户端（内嵌）
│   ├── index.html           # 统一登录页
│   └── screen.html          # 演练监视大屏
├── migrations/              # 数据库迁移（210 up + 86 down = 296 文件，
│                            #   0001_init → 0275_pm_budget_adjust）
├── deploy/
│   ├── docker-compose.yml   # 容器编排
│   ├── docker-dist/         # 生产镜像构建（Dockerfile/entrypoint/中文字体）
│   ├── install/             # install.sh 一键安装 + 基线快照 + pack-offline.sh
│   ├── upgrade/             # upgrade.sh + manifest.json 升级链
│   ├── vuln-scan-worker/    # 独立漏洞扫描 worker 容器
│   ├── linux/               # 裸机方案（systemd/Caddy/nginx）
│   └── release/             # 发版脚本
├── scripts/                 # 开发构建/验证/运维脚本（build.ps1、docker-up 等）
├── docs/                    # 开发文档（安全指南、升级记录、审查报告等）
├── wiki/                    # Wiki 页面源文件
├── VERSION                  # 版本文件（当前 1.6.1）
└── docker-compose.yml       # 根编排入口
```

## 角色体系

系统内置 12 个基础角色（与 roles 表一致，定义于 `server/internal/auth/rbac.go`），后续迁移追加岗位角色（采购办 `procurement`、院办 `office`、检验/法务/保险等科室角色）与用户自定义角色（数据安全管理员 `role_mvnaewi63am`）：

- **院内**：平台管理员（platformadmin）、院应急指挥部（commander）、计算机信息中心负责人（itlead）、信息中心值班（duty）、网络安全管理员（netsec）、系统管理员（sysadmin）、分管院长（vicepresident）、医务科负责人（medlead）、临床科室（clinical）
- **院外**（仅可查看上报材料）：卫健局（healthbureau）、网信办（cac）、公安网安（cyberpolice）

主系统侧采用**模块 × 动作**权限矩阵（17 个模块、read/create/update/delete/approve/export 动作位），菜单与权限位由服务端 `/api/mlps/nav` 按角色裁剪下发，前端不硬编码角色权限；AI 助手的检索与实时查询同样按模块权限与数据范围裁剪。详见 [权限矩阵](https://gitee.com/habeas/hospital-oms/wiki/Permissions)。

## 快速开始

### 环境要求

- Docker 与 Docker Compose（Compose v2.20+）
- MySQL 8.0（使用 Docker 部署时不需要单独安装）

### 离线安装（内网环境推荐）

将目标机目录置为（安装目录默认 `/opt/hospital-oms`）：

```text
install.sh
mlps-oms-1.6.1.tar.gz
mysql-8.0.tar.gz
```

执行安装：

```bash
sudo bash install.sh --mode offline
```

安装器会自动完成：前置检查 → 检查/安装 Docker 与 Compose → 导入镜像 → 生成随机强口令 `.env`（权限 600）→ 启动 MySQL → **恢复基线快照**（全新安装不重放迁移链）→ 启动应用并健康检查 → 打印访问地址与一次性初始口令。

> 基线快照已内嵌在 `install.sh` 中；`bash install.sh --help` 末尾会打印内嵌版本与 SHA256。`install.sh` 与升级脚本随交付渠道提供，不在公开仓库中。

### 在线安装（可联网环境）

```bash
sudo bash install.sh --image-source swr   # 国内推荐
sudo bash install.sh --image-source ghcr  # 国外网络
```

安装完成后访问 `http://<服务器IP>:8090`，初始账号 `admin` / `platformadmin`，一次性口令仅打印一次并写入 `/opt/hospital-oms/.env`；**首次登录必须立即改密**。

### 镜像与版本支持

当前仅支持 **1.6.0 / 1.6.1**（最低支持版本 **1.6.0**），更早的历史版本不再提供镜像、安装包与升级清单：

```bash
# 华为云 SWR（国内推荐）
docker pull swr.cn-east-3.myhuaweicloud.com/chenjinxiang/hospital-oms:1.6.1
docker pull swr.cn-east-3.myhuaweicloud.com/chenjinxiang/hospital-oms:1.6.0
docker pull swr.cn-east-3.myhuaweicloud.com/chenjinxiang/hospital-oms-worker:1.0.37
# GitHub GHCR（国外网络）
docker pull ghcr.io/chenjinxiang1980/hospital-oms:1.6.1
docker pull ghcr.io/chenjinxiang1980/hospital-oms:1.6.0
docker pull ghcr.io/chenjinxiang1980/hospital-oms-worker:1.0.37
```

`deploy/upgrade/manifest.json` 仅登记 1.6.0 与 1.6.1，并声明 `min_supported_version=1.6.0`；低于 1.6.0 的版本会被升级工具明确拒绝并提示先升级到 1.6.0。本地 compose 仍使用 `mlps-oms:1.6.1` 等本地 tag（`docker tag <拉取镜像> mlps-oms:<版本>`），避免生产容器漂移。

### 升级

容器部署统一使用 `deploy/upgrade/upgrade.sh`（备份 → 迁移 → 拉镜像 → 重建 app → 健康校验，失败自动回滚）。升级链与镜像 digest 见 `deploy/upgrade/manifest.json`：当前支持 **1.6.0 → 1.6.1**（无新增迁移，`schema_migrations` 共 210 条，末条 `0275_pm_budget_adjust`），最低支持版本 1.6.0；历史版本不再提供镜像与自动升级清单。

## 环境变量

关键环境变量见 `.env.example`，应用启动时自动读取 `.env`。主要分组：

| 分组 | 变量 | 说明 |
|---|---|---|
| 数据库 | `DB_*` | 连接、TLS、CA；数据库名固定 `drill_system` |
| 认证 | `JWT_SECRET`、`JWT_TTL`、`SESSION_SECRET` | JWT 与会话 |
| 登录防护 | `LOGIN_MAX_FAILURES`、`LOGIN_LOCK_MINUTES`、`CAPTCHA_ENABLED`、`CAPTCHA_TTL` | 失败锁定与验证码 |
| 加密 | `MLPS_ACCOUNT_PWD_KEY`（资产账号口令）、`BACKUP_PASSPHRASE`（备份加密）、`AI_MODEL_KEY`（可选，模型 API Key 加密密钥） | 缺失时拒绝写入/启动 |
| TLS | `TLS_ENABLED`、`HTTPS_CERT_FILE`、`HTTP_REDIRECT_TO_HTTPS`、`ALLOW_INSECURE_HTTP` | 生产默认建议开启 |
| 网络 | `ALLOW_ORIGINS`、`TRUSTED_PROXIES`、`TRUST_PROXY_FORWARDED`、`PROXY_TRUST_TOKEN` | 反代信任链 |
| 审计 | `AUDIT_RETENTION_DAYS`、`AUDIT_PRUNE_DSN`、`AUDIT_PRUNE_APPROVED_BY`、`AUDIT_SYSLOG_ADDR` | 默认不自动清理 |
| WAF | `WAF_ENABLED`、`WAF_API_BASE`、`WAF_API_TOKEN` 等 | 雷池 WAF 接入 |
| SIP | `SIP_*`、`SIP_SYSLOG_*`（UDP/TCP :514）、`SIP_LOGGER_*` | 深信服态势感知接入 |
| AI 助手 | `AI_MODEL_KEY`；模型地址/模型名/超时/并发/检索参数在系统设置 → AI 助手配置页维护（`settings` 表 `ai.config`） | 外部 Ollama / OpenAI 兼容服务 |
| 限流 | `RATE_LIMIT_GLOBAL`、`RATE_LIMIT_AUTH`、`RATE_LIMIT_SCREEN` | 全局/认证/大屏 |

> 完整说明与默认值见 [wiki/配置项](https://gitee.com/habeas/hospital-oms/wiki/Configuration)。

## 安全特性

- 登录验证码、失败锁定、一次性初始口令、首登强制改密
- 密码 scrypt 哈希、JWT + sessions 表双令牌、角色切换审计
- 防篡改审计日志：SHA256 哈希链、只追加、默认不自动清理、可选 Syslog 外发
- 三权分立 + 应急限时代行（break-glass），恢复操作需第二复核人
- 上传安全：magic 校验、可选杀毒、隔离清理；媒体文件鉴权访问
- CSP 启动时按页面内联脚本计算 sha256（不用 unsafe-inline）、HSTS、BodyLimit
- IP/CIDR 白名单基于真实 TCP 对端判定，不信任 `X-Forwarded-For`
- 备份 AES-256-GCM（PBKDF2 派生），口令缺失拒绝启动
- AI 助手：按 RBAC 与数据范围裁剪，凭据/密钥/手机号脱敏，引用与问答落库留痕

## 文档导航

| 文档 | 说明 |
|------|------|
| [项目首页](https://gitee.com/habeas/hospital-oms/wiki/Home) | 系统定位、功能概览、版本演进 |
| [模块说明](https://gitee.com/habeas/hospital-oms/wiki/Modules) | 各业务模块操作口径 |
| [权限矩阵](https://gitee.com/habeas/hospital-oms/wiki/Permissions) | 角色与模块权限明细 |
| [安装指南](https://gitee.com/habeas/hospital-oms/wiki/Installation) | 在线/离线安装步骤 |
| [升级指南](https://gitee.com/habeas/hospital-oms/wiki/Upgrade) | 升级链、回滚与检查 |
| [配置项](https://gitee.com/habeas/hospital-oms/wiki/Configuration) | 环境变量完整说明 |
| [备份与恢复](https://gitee.com/habeas/hospital-oms/wiki/Backup-and-Restore) | 加密备份、恢复流程 |
| [常见问题](https://gitee.com/habeas/hospital-oms/wiki/FAQ) | 安装、升级、使用 FAQ |
| [评分与剧本口径](https://gitee.com/habeas/hospital-oms/wiki/Scoring-and-Scenarios) | 演练评分规则 |
| 安全指南 | 部署与运维安全要求（`docs/security-guide.md`，随交付提供） |
| 从源码构建 | 开发构建与数据库迁移（`docs/build-from-source.md`，随交付提供） |
| Linux 部署 | systemd / 裸机部署（`docs/linux-deployment.md`，随交付提供） |

## 版本说明

当前版本：**v1.6.1**（2026-12 发布）。当前支持版本：

- **1.6.0**：全系统对外名称统一为「医院信息科运维管理系统」，更新 README/wiki/docs、部署路径示例（`/opt/hospital-oms`）与镜像仓库地址（`hospital-oms` / `hospital-oms-worker`）；无新增迁移（`schema_migrations` 维持 210 条），无业务逻辑与导航结构变更；镜像 `hospital-oms:1.6.0`、worker `hospital-oms-worker:1.0.37`。
- **1.6.1**：四项缺陷修复与功能增强——安全设备告警明细批量导出 Excel；工单号唯一索引 1062 修复（统一「进程内唯一临时号 + 同事务回写正式编号」并对 1062/1213/1205 有限重试）；安全设备告警转工单描述前置【告警信息】区块（8 项字段，缺失显示「—」）；值班排班导入仅平台管理员可操作；无新增迁移（沿用 `0275_pm_budget_adjust`，共 210 条），worker 沿用 `hospital-oms-worker:1.0.37`；镜像 `hospital-oms:1.6.1`。

> 历史版本（1.5.9 及更早）不再提供镜像、安装包与升级清单；升级仅支持 1.6.0 → 1.6.1。

> **一库两壳说明**：登录后从主系统菜单"进入应急演练"按身份切换进入演练子系统；演练侧角色与主系统共用 roles/users 表。全新安装恢复基线快照，升级走 `upgrade.sh` 迁移链。

## 支持

- 仓库：GitHub [https://github.com/chenjinxiang1980/hospital-oms](https://github.com/chenjinxiang1980/hospital-oms) / Gitee [https://gitee.com/habeas/hospital-oms](https://gitee.com/habeas/hospital-oms)（仅 README、Wiki 与发布说明）
- Wiki: [https://gitee.com/habeas/hospital-oms/wikis/Home](https://gitee.com/habeas/hospital-oms/wikis/Home)
- 镜像源：`swr.cn-east-3.myhuaweicloud.com/chenjinxiang/hospital-oms`（国内）/ `ghcr.io/chenjinxiang1980/hospital-oms`（国外）；worker：`hospital-oms-worker:1.0.37`；当前支持 tag `1.6.1` / `1.6.0`

## 许可证

本项目采用 MIT 许可证 - 详见 [LICENSE](LICENSE) 文件
