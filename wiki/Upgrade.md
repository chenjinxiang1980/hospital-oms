# 升级

容器部署统一使用 `deploy/upgrade/upgrade.sh`。升级流程：备份 → 数据库迁移 → 拉取镜像 → 重建 app → 健康校验；失败自动回滚。

当前支持版本：**1.6.0 / 1.6.1**（最低支持版本 **1.6.0**）。升级清单 `deploy/upgrade/manifest.json` 仅保留 1.6.0 与 1.6.1 两条，并声明 `min_supported_version=1.6.0`；**低于 1.6.0 的历史版本不再提供镜像与自动升级清单**，升级工具会明确提示「当前版本低于最低支持版本 1.6.0，请先升级到 1.6.0」并退出（退出码 11），不会静默失败或误判为可升级，`--force-chain` 也不能绕过该限制。

## 查看状态与预演

```bash
sudo bash deploy/upgrade/upgrade.sh --status
sudo bash deploy/upgrade/upgrade.sh --to 1.6.1 --dry-run
```

`--status` 会显示当前版本、清单版本 `1.6.0 1.6.1` 以及最低支持版本 `1.6.0`。

## 执行升级

```bash
sudo bash deploy/upgrade/upgrade.sh --to 1.6.1
```

当前版本探测不准时可显式指定来源与目标版本（`--from` 低于 1.6.0 同样会被拒绝）：

```bash
sudo bash deploy/upgrade/upgrade.sh --from 1.6.0 --to 1.6.1 --dir /opt/hospital-oms
```

### 1.6.0 → 1.6.1 升级要点

1.6.1 为**缺陷修复与功能增强版本**：安全设备告警明细批量导出 Excel；工单号唯一索引 1062 修复；安全设备告警转工单描述前置【告警信息】区块；值班排班导入仅平台管理员可操作。**无新增迁移**（`schema_migrations` 维持 **210 条**，沿用 `0275_pm_budget_adjust`），worker 无变更（沿用 `hospital-oms-worker:1.0.37`）。镜像 `hospital-oms:1.6.1` 已推送 GHCR 与华为云 SWR（digest `sha256:a1c6f3243054bfce9e78ff65c1a486f34a8aaa454fd5f836659609f9d9ea26ad`），`upgrade.sh` 可直接按清单拉取并校验 digest；本地 compose 仍使用 `mlps-oms:1.6.1` 本地 tag。升级前确认磁盘空间足够（清单要求 ≥ 2GB 可用），避开演练进行中时段。

### 1.6.0（最低支持版本）说明

1.6.0 为**更名与文档版本**：对外名称统一为「医院信息科运维管理系统」，镜像仓库统一为 `hospital-oms` / `hospital-oms-worker`，安装目录示例按 `/opt/hospital-oms`；技术标识保持不变（数据库名 `drill_system`、表前缀 `gp_`、接口前缀 `/api/mlps`、本地 tag `mlps-oms:1.6.0` / 容器名 `mlps-oms-app` 等）。既有数据库 `settings.brand_system_name` 若仍为旧默认名，`/api/system/brand` 读取时自动映射为新名称，不需要新增迁移；`schema_migrations` 为 210 条。镜像 `hospital-oms:1.6.0` 已推送两个仓库（digest `sha256:e04b5c915493b78ba6eb7d8480d650502e8e13f3db392d567490feda895ff5fa`）。

### 低于 1.6.0 的实例

1.5.9 及更早的**历史版本不再提供镜像、安装包与自动升级清单**，本工具不再包含旧版本升级链。若现网仍在 1.6.0 以下，请先联系交付渠道按历史资料人工升级到 1.6.0（确认 `/api/health` 的 `version=1.6.0`、`schema_migrations` 为 210 条），再使用本工具升级到 1.6.1。旧线（0.5.0–1.0.8）清单仅归档在 `deploy/upgrade/archive/manifest-legacy-1.0.8.json` 供追溯，不参与当前升级。

## 升级矩阵（当前支持）

| 路径 | 迁移条数 | 含 DDL | 说明 |
|---|---|---|---|
| 1.6.0 → 1.6.1 | 0 | 否 | 四项缺陷修复与功能增强；镜像 `hospital-oms:1.6.1` 已推送 SWR / GHCR，worker 沿用 `hospital-oms-worker:1.0.37` |
| 低于 1.6.0 → 1.6.1 | — | — | 拒绝：提示「当前版本低于最低支持版本 1.6.0，请先升级到 1.6.0」并退出（退出码 11）；历史版本不再提供镜像与升级清单 |

> 当前仓库末条迁移为 `0275_pm_budget_adjust`（1.6.0 / 1.6.1 均无新增迁移，`schema_migrations` 共 210 条）。升级前请确认已有最新备份与足够磁盘空间。

## 回滚

- 升级工具在迁移或重建失败时自动回滚；
- 1.6.1 未新增迁移，仅应用层回退时可将镜像 tag 切回 `mlps-oms:1.6.0` 并重建 app；如已执行任何数据变更或需彻底恢复，按 [备份与恢复](Backup-and-Restore) 整库恢复到升级前备份；
- 整库恢复会丢失备份时点之后写入的数据，并可能使已删除数据重新出现；
- 升级前请保留 `mlps-oms:1.6.0`（以及 `rollback-pre-1.6.1-*` 等带 tag 回滚镜像），不要 `docker image prune` 清理到只剩 1.6.1；
- 历史版本（1.5.9 及更早）不再提供回滚镜像与回滚模板。

## 升级前检查

1. 确认已配置 `BACKUP_PASSPHRASE`，备份可正常生成；
2. 确认磁盘空间足够存放备份与新旧镜像；
3. 记录当前版本（`/api/health` 或 `--status`，必须在 1.6.0 及以上）；
4. 避开演练进行中时段。
