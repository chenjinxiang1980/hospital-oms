# 安装

**最终用户不需要 Go、不需要 Node.js/npm，也不需要 clone 源码。** 只需要一台 Linux（优先 openEuler 24.03 LTS-SP1，支持 openEuler/CentOS/UOS/麒麟 V10 与 x86_64/aarch64/LoongArch64）和 Docker 环境：

- **在线**：从交付渠道获取 `install.sh`（基线快照已内嵌），镜像从 GHCR / 华为云 SWR 拉取；
- **离线**：把 `install.sh`、应用镜像 tar、MySQL 镜像 tar 与 worker 镜像 tar 放同一目录，一条命令安装，目标机无需外网。

> 仓库 `hospital-oms` 按闭源原则仅发布 README、Wiki 与发布说明；`install.sh`、升级脚本与源码随交付渠道提供，不在公开仓库中。
> 当前仅支持 **1.6.0 / 1.6.1**（最低支持版本 1.6.0）；历史版本不再提供镜像、安装包与升级清单。镜像仓库为 `hospital-oms` / `hospital-oms-worker`，本地镜像 tag 与容器名沿用 `mlps-oms` 技术标识。

## 前置条件

| 项 | 要求 |
|---|---|
| 操作系统 | Linux（openEuler / CentOS / 统信 UOS / 麒麟 V10）；**优先 openEuler 24.03 LTS-SP1**（实机验证）；架构支持 x86_64 / aarch64 / LoongArch64（离线场景用 `pack-offline.sh` 打包） |
| 权限 | root（`sudo`） |
| 容器 | Docker Engine 20.10+ 与 Compose v2（`docker compose`）；未安装时在线用 openEuler 源，离线用 `pack-offline.sh --with-rpms` 打出的 RPM |
| 内存 | ≥ 2 GB |
| 磁盘 | 安装目录所在分区 ≥ 3GB 可用（建议 ≥ 5GB）；离线场景另需镜像 tar（应用 + MySQL + worker，约 600 MB） |
| 端口 | 8090（应用）空闲；3306 仅绑定 127.0.0.1；启用应用内 TLS 时 8443 |
| 目录 | 默认 `/opt/hospital-oms`；自定义 `--install-dir` 时**父目录必须已存在** |
| 网络 | 在线路径可达 GHCR 或华为云 SWR；离线路径不需要外网 |

## 路径一：在线安装（只下一个文件，推荐）

从交付渠道获取 `install.sh` 后执行：

```bash
sudo mkdir -p /opt/hospital-oms-installer
cd /opt/hospital-oms-installer
# 将交付提供的 install.sh 放到当前目录后：
sudo bash install.sh --image-source swr   # 国内推荐
# 或
sudo bash install.sh --image-source ghcr  # 国外网络
```

- 基线快照已内嵌在 `install.sh` 里，**不需要再下载 baseline 相关文件**；`bash install.sh --help` 末尾会打印内嵌版本与 SHA256。
- 已装 Docker/Compose 时，安装器只拉镜像、建库、恢复基线、起应用。
- 仓库地址：GitHub `https://github.com/chenjinxiang1980/hospital-oms` / Gitee `https://gitee.com/habeas/hospital-oms`（仅 README、Wiki 与发布说明）。

安装器会依次完成：前置检查 → 检查/安装 Docker 与 Compose → 选择镜像源并拉取镜像 → 生成随机强口令 `.env`（权限 600）→ 启动 MySQL → 恢复内嵌基线快照（结构 + 参照数据）→ 启动应用并健康检查 → 打印访问地址与一次性初始口令。

> 内嵌基线快照仍为 **1.0.1**（`EMBEDDED_BASELINE_VERSION=1.0.1`，仅作为建库种子，不代表应用版本）。应用镜像版本按仓库/离线包 `VERSION`（当前 **1.6.1**）或远端注册表最新稳定 tag 解析；当前注册表仅提供 **1.6.0 / 1.6.1**，安装器已加最低版本保护：低于 1.6.0 的目标版本会明确报错退出，不会去拉取新仓库中不存在的旧 tag。启动后由 entrypoint 自动把迁移从基线补齐到目标版本末条（当前共 210 个版本，末条 `0275_pm_budget_adjust`）。

## 路径二：离线安装（install.sh 与镜像 tar 同目录，内网首选）

目标机目录里放四个文件：

```text
install.sh
mlps-oms-1.6.1.tar.gz
mysql-8.0.tar.gz
vuln-scan-worker-1.0.37.tar.gz
```

然后执行：

```bash
sudo bash install.sh --mode offline
```

镜像 tar 可从新镜像仓库获取，例如在能联网的机器上导出：

```bash
docker pull swr.cn-east-3.myhuaweicloud.com/chenjinxiang/hospital-oms:1.6.1
docker tag  swr.cn-east-3.myhuaweicloud.com/chenjinxiang/hospital-oms:1.6.1 mlps-oms:1.6.1
docker save mlps-oms:1.6.1 | gzip -1 > mlps-oms-1.6.1.tar.gz

docker pull swr.cn-east-3.myhuaweicloud.com/chenjinxiang/hospital-oms-worker:1.0.37
docker tag  swr.cn-east-3.myhuaweicloud.com/chenjinxiang/hospital-oms-worker:1.0.37 mlps-oms-worker:1.0.37
docker save mlps-oms-worker:1.0.37 | gzip -1 > vuln-scan-worker-1.0.37.tar.gz

docker pull mysql:8.0
docker save mysql:8.0 | gzip -1 > mysql-8.0.tar.gz
```

> 需安装 1.6.0 时，把上述 `1.6.1` 换成 `1.6.0` 即可（应用镜像 `hospital-oms:1.6.0`、本地 tag `mlps-oms:1.6.0`）；worker 版本仍为 `1.0.37`。1.5.9 及更早的历史版本不再提供镜像、安装包与升级清单。

目标机不需要外网，也不需要仓库源码；安装器自动发现同目录 tar 并导入。未装 Docker 时需先安装引擎与 Compose v2，或使用 `pack-offline.sh --with-rpms` 打出的含 `rpms/` 的离线目录（配合 `--offline-dir`）。离线镜像包文件名需为 `mlps-oms-<版本>.tar.gz`（本地 tag 约定）；若没有 `VERSION` 文件，安装器会从该文件名解析应用版本。

## 安装后：访问与初始口令

- 浏览器访问 `http://<服务器IP>:8090`（登录页是 `/`）。
- 健康检查：`curl -fsS http://127.0.0.1:8090/api/health`，`version` 应为实际部署版本（当前版本 **1.6.1**，或安装时指定的 **1.6.0**）。
- 初始账号：`admin`、`platformadmin`；口令在安装结束时**只打印一次**，同时写入 `/opt/hospital-oms/.env`（权限 600）。
- **首次登录必须立即修改初始口令**；改密后 `.env` 中的一次性口令失效。未改密前可用 `sudo bash install.sh --show-secrets` 再次打印。

## 镜像源选择

| 参数 | 说明 |
|---|---|
| `--image-source auto` | 默认，自动探测；交互三选一（1=SWR 回车即走），非交互国内优先 SWR |
| `--image-source ghcr` | `ghcr.io/chenjinxiang1980/hospital-oms:<版本>`（国外网络） |
| `--image-source swr` | `swr.cn-east-3.myhuaweicloud.com/chenjinxiang/hospital-oms:<版本>`（国内推荐） |
| `--image-source local` | 使用本地镜像 tar（等价 `--mode offline`），不访问镜像仓库 |

应用镜像 tag 与仓库根目录 `VERSION` 一致（当前 `1.6.1`；当前注册表提供 `1.6.1` 与 `1.6.0`），可用 `--version` 覆盖（低于 `1.6.0` 会被拒绝）。worker 镜像独立按 `WORKER_VERSION`（当前 `1.0.37`）从 `hospital-oms-worker:1.0.37` 拉取或使用本地 `mlps-oms-worker:1.0.37` / `vuln-scan-worker:1.0.37`。镜像仓库名为 `hospital-oms` / `hospital-oms-worker`，本地镜像 tag 与容器名（`mlps-oms-app` 等）沿用技术标识，不随系统更名调整。

## 容器名与多实例

容器名跟随 compose 项目名（`--project`）：

| `--project` | 容器名 |
|---|---|
| `mlps-oms`（默认） | `mlps-oms-mysql` / `mlps-oms-app` |
| 任意其它名称（如 `drilltest`） | `<项目名>-mysql` / `<项目名>-app` |

同一台机器上跑第二套时，必须同时更换安装目录、项目名与端口，两套互不影响：

```bash
sudo bash install.sh \
  --install-dir /home/test/hospital-oms --project drilltest \
  --port 18090 --mysql-port 13306
```

`docker logs`、`docker exec` 等命令里的容器名请按上表替换。

## 已安装过：重装还是升级

检测到安装目录已存在且非空时，安装器直接停止（退出码 28），不会覆盖数据：

```bash
# A. 不保留数据：删除原目录、容器与数据卷后重装（交互输入 DELETE 确认）
sudo bash install.sh --reinstall

# 非交互环境必须显式提供确认词
sudo bash install.sh --reinstall --confirm DELETE

# B. 保留数据：用升级工具（备份 → 迁移 → 重建 app → 校验，失败回滚）
sudo bash deploy/upgrade/upgrade.sh --to 1.6.1 --dir /opt/hospital-oms
```

升级工具不在 `install.sh` 内，随交付渠道提供（`upgrade.sh`、`manifest.json` 与 `lib/` 下 6 个脚本，共 8 个文件）：

```bash
sudo mkdir -p /opt/hospital-oms-upgrade/lib && cd /opt/hospital-oms-upgrade
# 将交付提供的 deploy/upgrade/ 下 8 个文件按原目录结构放到当前目录后：
sudo bash upgrade.sh --to 1.6.1 --dir /opt/hospital-oms
```

当前升级链仅支持 **1.6.0 → 1.6.1**；低于 1.6.0 的实例运行升级工具会收到「当前版本低于最低支持版本 1.6.0，请先升级到 1.6.0」提示并退出。

## 安装后检查

```bash
docker compose -f /opt/hospital-oms/docker-compose.yml ps
curl -fsS http://127.0.0.1:8090/api/health
```

容器均为 `healthy`、健康检查 `version` 与部署版本一致后，浏览器访问 `http://<服务器IP>:8090`。

## 开发者路径（不是部署路径）

最终用户部署不需要 Go、Node.js/npm 或源码。只有需要自行编译二进制、做二次开发或物理机 systemd 部署时，才看（以下文档随交付渠道提供）：

- `docs/build-from-source.md`：从源码构建与升级数据库
- `docs/linux-deployment.md`：Linux 部署指南（systemd / 源码）
- `docs/install-docker-openeuler.md`：一键安装完整参数与故障处置
