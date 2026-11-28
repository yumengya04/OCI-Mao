# OCI-Mao

OCI-Mao 是一个中文 Oracle Cloud Infrastructure 管理面板。可以在同一个页面管理多个租户的实例、网络和后台任务，也可以查看日志、打开 WebSSH 或串行控制台。桌面和手机浏览器均可使用。

**当前版本：0.1.3** · [版本下载与更新记录](https://github.com/yumengya04/Oci-Mao/releases) · [查看安装脚本](install.sh)

## 一键安装

在 **Linux 服务器的 root Bash 终端**执行下面这一行。支持 AMD64 和 ARM64；需要预先安装 `curl`、Python 3、Docker Engine 和 Docker Compose V2。

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/yumengya04/Oci-Mao/main/install.sh) install
```

首次安装默认使用 `/opt/oci-mao`。脚本会下载闭源安装包，校验 SHA256 并启动服务，不会替你安装 Docker。**面板、日志和终端共用 8501，不需要开放 8502。**

### 首次访问

1. 在服务器本机打开 `http://127.0.0.1:8501`。从自己的电脑访问时，可先在电脑上运行 `ssh -N -L 8501:127.0.0.1:8501 用户名@服务器地址`，保持连接，再打开同一地址。使用隧道时不必向公网开放面板端口。
2. 按页面提示创建管理员。没有预设账号或密码。
3. 进入「租户配置」添加 OCI 用户 OCID、租户 OCID、区域、API 指纹和对应私钥。公钥需要先登记到该 OCI 用户；批量导入支持 INI 和对应的 PEM 文件。

## 0.1.3 有什么变化

日志现在直接显示在面板里，不再打开第二个窗口。普通消息用深灰正文，警告和错误分别用文字标签标明。可以按级别筛选、搜索关键词；点「清空」只会清空当前视图，点「显示已有日志」即可恢复。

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

升级前先备份，继续使用原部署目录和 Compose 项目。恢复配置会暂停后台任务并撤销登录会话。**不要用 `docker compose down -v` 重装**：它会删除保存数据库和加密密钥的数据卷。要迁移全部运行数据，请备份整个数据卷，而不只是导出配置。

## 常见问题

- **命令提示 `syntax error near unexpected token`？** `<(...)` 是 Bash 的进程替换语法，请在 Bash 中执行；需要提权时先进入 root Bash，不要在整条命令前直接加 `sudo`。
- **服务启动了，浏览器打不开？** 先运行 `ocimao status`。若服务器本机能访问，检查 SSH 隧道或 HTTPS 反向代理。管理面板不宜直接暴露在公网。
- **下载提示 404 或校验失败？** 确认 [Releases](https://github.com/yumengya04/Oci-Mao/releases) 中存在对应标签和同版本安装包，例如标签 `0.1.3` 对应无扩展名文件 `OCI-Mao-0.1.3`。校验失败时不要跳过校验。
- **需要离线校验？** 在 [install.sh](install.sh) 中查看 `--sha256`、`--version` 和 `--check` 说明。本地安装包仍须来自可信来源；首次构建镜像通常需要联网。

## 分发与许可

项目闭源分发。公开仓库提供说明和安装脚本，Releases 提供 Linux 双架构二进制安装包，不包含原始业务源码。浏览器收到的 HTML、CSS 和 JavaScript 仍可查看。第三方组件沿用各自的许可证。
