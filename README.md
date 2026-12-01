# OCI-Mao

OCI-Mao 是一个中文 Oracle Cloud Infrastructure 管理面板。可以在同一个页面管理多个租户的实例、网络和后台任务，也可以查看日志、打开 WebSSH 或串行控制台。桌面和手机浏览器均可使用。

**当前版本：0.1.5** · [下载 Linux 保护版](https://github.com/yumengya04/Oci-Mao/releases/tag/0.1.5) · [安装脚本](install.sh)

[![点击部署到 Cloudflare Workers](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/yumengya04/Oci-Mao)

**没有服务器？** 点击上方按钮部署 Workers + D1 版，无需 Docker、付费 Containers 或外部数据库。[首次配置与功能范围](#部署到-cloudflare-workers)

## 一键安装

在 **Linux 服务器的 root Bash 终端**执行下面这一行。支持 AMD64 和 ARM64；需要预先安装 `curl`、Python 3、Docker Engine 和 Docker Compose V2。

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/yumengya04/Oci-Mao/main/install.sh) install --version 0.1.5
```

首次安装默认使用 `/opt/oci-mao`。脚本会下载闭源安装包，校验 SHA256 并启动服务，不会替你安装 Docker。**面板、日志和终端共用 8501，不需要开放 8502。**

### 安装时选数据库

0.1.4 首次安装时可选择 SQLite、PostgreSQL、MySQL 或 MariaDB；升级原有部署会沿用已有数据库，不会自动迁移。

| 首次安装选项 | 直接按回车时 |
| --- | --- |
| **1. SQLite**（默认） | 使用数据卷中的数据库文件，无需账号或密码。非交互首次安装也用 SQLite。 |
| **2. 托管 PostgreSQL** | 安装器启动 PostgreSQL 16 容器。数据库名和应用账号默认均为 `oci_mao`；密码留空则为本次部署随机生成。也可以自定密码，输入不回显，需输两次。数据库不发布宿主机端口。 |
| **3. 已有 PostgreSQL** | 填写容器能访问的主机名或 IP，默认端口 `5432`；库名和账号默认均为 `oci_mao`。密码留空时使用安装进程的 `PGPASSWORD`，未设置则尝试无密码连接。安装器不会创建或重设外部账号密码。 |
| **4. 托管 MySQL / 6. 托管 MariaDB** | 分别启动 MySQL 8.4 或 MariaDB 11.4。库名和应用账号默认均为 `oci_mao`；密码回车自动生成，也可自定。不发布宿主机的 `3306`。 |
| **5. 已有 MySQL / 7. 已有 MariaDB** | 填写主机名或 IP，默认端口 `3306`。密码回车使用安装进程的 `MYSQL_PWD`，未设置时尝试无密码。连接检查会核对数据库产品、版本及空库状态。不会修改远端账号或密码。 |

已有 PostgreSQL 需要 16 或更高版本。先创建专用数据库，给应用账号连接权限，并让它拥有空的 `oci_mao` schema（或允许它在该库创建 schema）。

已有 MySQL 需要 8.4 或更高版本；MariaDB 需要 11.4 或更高版本。请准备专用空库和普通应用账号，并在该库授予 `SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, INDEX, TRIGGER`。日志计数使用触发器：若服务启用二进制日志且不允许普通账号创建触发器，请由数据库管理员确认策略；不要把全局管理权限授予面板。托管模式会在自己的容器内完成设置。

`127.0.0.1` 在面板容器内不是宿主机地址。外部连接默认要求 TLS（`require`），这不等同于验证服务器证书和主机名；只在可信网络内选择 `disable`。连接检查失败可重填或取消。

数据库选择只在全新部署时询问。修复或升级沿用原配置，**不会在不同数据库之间自动迁移数据**。数据库凭据保存在安装目录的 `.env`（首次创建权限 `0600`）；密码字段使用可还原编码，不是加密。不要分享该文件、它的回滚副本或完整的 `docker compose config` 输出。

### 首次访问

1. 在服务器本机打开 `http://127.0.0.1:8501`。从自己的电脑访问时，可先在电脑上运行 `ssh -N -L 8501:127.0.0.1:8501 用户名@服务器地址`，保持连接，再打开同一地址。使用隧道时不必向公网开放面板端口。
2. 按页面提示创建管理员。没有预设账号或密码。
3. 进入「租户配置」添加 OCI 用户 OCID、租户 OCID、区域、API 指纹和对应私钥。公钥需要先登记到该 OCI 用户；批量导入支持 INI 和对应的 PEM 文件。

## 部署到 Cloudflare Workers

1. [打开 Cloudflare 部署向导](https://deploy.workers.cloudflare.com/?url=https://github.com/yumengya04/Oci-Mao)，选择自己的账户，给 `DB` 新建专用 D1 数据库。
2. 配置两个 **Secrets**：`ADMIN_PASSWORD` 为至少 16 个字符的管理员密码；`DATA_KEY` 为 32 字节随机密钥的标准 Base64，可用 `openssl rand -base64 32` 生成。妥善备份密钥，升级时沿用原值，不要提交到 Git。若向导没有询问，在 Worker 设置中添加后重新部署。
3. 打开 Cloudflare 分配的 HTTPS 地址，用 `admin` 和刚设置的密码登录。首次访问会建表，不会导入本机面板的租户或任务。

首页的「点击部署到 Cloudflare Workers」使用本仓库的 **0.1.5 Workers + D1 模板**。不需要 Docker、Containers 或 PostgreSQL。已有部署升级时保留原来的 D1 绑定和 `DATA_KEY`。

| 可选功能 | 配置 |
| --- | --- |
| Telegram 通知 | 配置 Secrets `TELEGRAM_BOT_TOKEN`、`TELEGRAM_CHAT_ID` 后，在面板发送测试消息并开启通知。 |
| R2 租户配置备份 | 将私有存储桶绑定为 `BACKUPS`。可立即或每 24 小时备份，恢复只补回缺失租户。 |
| WebSSH | 设置 `SSH_TARGETS` 主机清单和经独立核对的 SHA256 主机指纹。 |
| OCI 串行控制台 | 使用有相应 IAM 权限的租户配置。服务提供受支持的连接格式和主机指纹时，可打开浏览器终端。 |

要取得保护包中对应的模板，在已安装 0.1.5 的部署目录运行以下命令。压缩包只含构建产物、配置和说明；解压后按其中的 README 配置和部署：

```bash
docker compose exec -T panel python -c 'import sys,_mao_resources as r; sys.stdout.buffer.write(r.read_bytes("deploy/workers-d1.zip"))' > workers-d1.zip
```

## 0.1.4 更新

- 新增 Workers + D1 部署模板，无需常驻服务器。
- Linux 安装向导支持 SQLite，以及托管或外接的 PostgreSQL、MySQL、MariaDB。
- 调整区域管理界面，Telegram 操作验证码保护可单独开关。

## 主要功能

| 场景 | 可用操作 |
| --- | --- |
| 租户与账户 | 批量导入、分组、搜索、冻结；查看 IAM 权限、配额、账单和支持工单 |
| 实例与存储 | 创建和管理实例、引导卷与块存储；换公网 IP 并同步 Cloudflare DNS |
| 云网络 | 管理 VCN、子网、网关、路由表、安全列表和网络安全组 |
| 任务与运维 | 创建、暂停和恢复开机任务；配置定时换 IP、实例守护和租户测活 |
| 远程访问与日志 | WebSSH、串行控制台、文件传输；查看、筛选和导出事件日志 |
| 通知与备份 | Telegram 通知、每日播报、加密配置备份；支持定时备份到 OCI 对象存储或阿里云 OSS |

可用操作取决于租户所在区域、服务配额和 OCI 用户的 IAM 权限。

## 日常管理

安装后输入 `ocimao` 打开菜单，也可以直接使用下列命令。非 root 用户需要相应管理权限。

| 想做什么 | 命令 |
| --- | --- |
| 查看服务状态或实时日志 | `ocimao status`、`ocimao logs` |
| 启动、停止或重启 | `ocimao start`、`ocimao stop`、`ocimao restart` |
| 查看当前版本或升级 | `ocimao version`、`ocimao upgrade` |
| 备份配置 | `ocimao backup /var/backups/oci-mao/config.zip` |
| 恢复配置 | `ocimao restore /var/backups/oci-mao/config.zip` |

升级前先备份，继续使用原部署目录和 Compose 项目。恢复配置会暂停后台任务并撤销登录会话。**不要用 `docker compose down -v` 重装**：它会删除数据卷。完整恢复需保留部署目录中的 `.env` 和面板数据卷（含 `secret.key`）。使用 PostgreSQL、MySQL 或 MariaDB 时，还要备份同一时间点的数据库、账号和权限；只复制面板卷不包含这些数据。请使用终端安装器升级这些部署。

## 常见问题

- **命令提示 `syntax error near unexpected token`？** `<(...)` 是 Bash 的进程替换语法，请在 Bash 中执行；需要提权时先进入 root Bash，不要在整条命令前直接加 `sudo`。
- **服务启动了，浏览器打不开？** 先运行 `ocimao status`。若服务器本机能访问，检查 SSH 隧道或 HTTPS 反向代理。管理面板不宜直接暴露在公网。
- **下载提示 404 或校验失败？** 确认 [Releases](https://github.com/yumengya04/Oci-Mao/releases) 中存在对应标签和同版本安装包，例如标签 `0.1.4` 对应无扩展名文件 `OCI-Mao-0.1.4`。校验失败时不要跳过校验。
- **需要离线校验？** 在 [install.sh](install.sh) 中查看 `--sha256`、`--version` 和 `--check` 说明。本地安装包仍须来自可信来源；首次构建镜像通常需要联网。

## 分发与许可

项目闭源分发。公开仓库提供说明、安装脚本和构建后的 Workers 模板；Release 提供 Linux 双架构二进制，不附 Python 业务源码或前端工程源码。模板中的 JavaScript 可以查看，原生二进制也不等于无法逆向。第三方组件沿用各自的许可证。
