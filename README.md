# OCI-Mao

面向 Oracle Cloud Infrastructure（OCI）的中文管理面板，把租户、实例、网络、开机任务、日志和自动化集中到一个工作台，支持桌面和手机浏览器。

**本项目采用闭源二进制分发。** 此仓库根目录仅提供项目说明与安装脚本，二进制安装包从 Releases 下载；公开下载二进制不代表授予开放源代码许可。安装包不提供原始业务源码，使用和再分发应遵守项目授权约定。第三方组件适用各自许可证。

- 项目仓库：<https://github.com/yumengya04/Oci-Mao>
- 本安装包版本：**0.1.2**
- 发布下载：[OCI-Mao Releases](https://github.com/yumengya04/Oci-Mao/releases)
- 安装入口：[install.sh](install.sh)

## 0.1.2 更新

本次更新重点优化面板的使用体验。增加 Telegram `/web_off` 和 `/web_on` 命令，授权管理员可关闭或开启网页面板。系统设置的网络代理支持按租户独立配置、继承系统代理或直连。

同时关闭 Streamlit 使用统计，优化菜单切换与后台读取，简化租户、身份域、用户和系统设置界面，补充身份域策略管理与日志筛选。

## 功能介绍

| 模块 | 主要功能 |
| --- | --- |
| 租户配置 | 添加与批量导入配置、私钥规范化、分组、搜索、冻结和加密保存 |
| 租户管理 | 租户信息、区间、IAM 策略、账户配额、账务、成本预算、区域订阅和云公告 |
| 身份与用户 | 身份域、安全策略、认证因素、用户与组、API 密钥、登录和审计日志 |
| 云实例 | 创建实例、开关机、形状调整、引导卷、块存储、IP 和 DNS 绑定 |
| 虚拟云网络 | VCN、子网、网关、路由、安全列表、NSG、流日志和网络负载均衡 |
| 开机任务 | 任务持久化、配置修改、并发执行、状态与日志、暂停恢复和重复提交保护 |
| 自动化 | 实例守护、定时换 IP、DNS 联动、流量与配额保护、租户测活 |
| DNS 与集成 | Cloudflare、阿里云 DNS、Cloudflare Workers 管理 |
| 远程终端 | WebSSH、串行控制台、多标签终端、文件传输和主机状态 |
| 通知与备份 | Telegram 通知、每日播报、加密配置备份、OCI 对象存储与阿里云 OSS 定时备份 |
| 支持与扩展 | OCI 支持工单、受保护的跟进记录、Oracle AI 工作空间和可选网关 |
| 系统设置 | 管理账户、登录保护、显示设置、代理、实时日志和更新配置 |

云功能是否可用，取决于租户订阅、区域、服务资格和 API 用户的 IAM 权限。新建实例、自动网络和相关资源采用普通默认名称，也可以自行命名。

## 安装前准备

推荐在 Linux 服务器上通过 Docker 部署。

| 项目 | 要求 |
| --- | --- |
| 架构 | x86_64（amd64）或 ARM64（arm64） |
| 软件 | Bash、curl、Python 3、Docker Engine 和 Docker Compose V2 |
| 权限 | 安装目录可写，并可访问 Docker；使用默认 `/opt/oci-mao` 时通常需要 `sudo` |
| 网络 | 可访问 GitHub、Docker 镜像仓库、Python 包源以及所使用的云服务 |
| 端口 | 宿主机回环地址的 8501、8502 可用 |
| 资源 | 建议从 2 核、2 GB 内存、10 GB 可用磁盘开始，按租户数量和任务并发调整 |

Python 3 用于安装包校验和解压；应用在 Docker 内运行 CPython 3.12，无需在主机安装业务依赖或编译工具。发布包未附带 Docker 镜像和第三方依赖缓存，首次安装需要下载它们。

Ubuntu / Debian 可先准备基础工具：

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl python3
```

Docker Engine 和 Compose V2 请按 [Docker 官方安装文档](https://docs.docker.com/engine/install/) 安装，并确认以下命令成功：

```bash
sudo docker info
docker compose version
```

`install.sh` 检查 Docker 环境，不自动安装 Docker 或修改系统的软件源。

## 快速安装

在服务器上下载这个仓库的安装脚本，然后执行：

```bash
curl -fL --retry 3 -o install.sh \
  https://raw.githubusercontent.com/yumengya04/Oci-Mao/main/install.sh
sudo bash install.sh install --dir /opt/oci-mao
```

`install` 直接执行安装。首次安装会取得 `0.1.2` 的二进制发布包，校验内容，解压到指定目录，构建 Docker 镜像并启动三个服务。同目录中的二进制安装包也可使用；离线安装请通过 `--sha256` 指定下文公布的正确摘要。

希望先选择操作时，运行 `sudo bash install.sh --dir /opt/oci-mao`。交互终端会先显示管理菜单，选择 **16）安装 / 修复** 开始安装；选择 0 退出不会下载或安装。已有部署会自动识别，完整安装目录可直接重建并启动，缺少文件时会下载校验对应版本后修复，保留原 `.env`、项目名和数据卷。

| 服务 | 用途 | 默认地址 |
| --- | --- | --- |
| `panel` | 浏览器管理面板 | `http://127.0.0.1:8501` |
| `worker` | 开机任务、守护、定时任务和备份 | 无公开端口 |
| `logs` | 日志、WebSSH 和串行控制台 | `http://127.0.0.1:8502/logs` |

安装完成后，打开面板并按页面提示创建管理员。没有预设的用户名或密码。

**服务器上的 `127.0.0.1` 指服务器本机。** 在自己的电脑访问服务器面板，请使用下面的 SSH 隧道或配置 HTTPS 反向代理。

## 完整安装过程

### 1. 下载并预检查

```bash
curl -fL --retry 3 -o install.sh \
  https://raw.githubusercontent.com/yumengya04/Oci-Mao/main/install.sh
sudo bash install.sh --dir /opt/oci-mao --check
```

首次安装或显式指定 `--version`、`--sha256` 时，预检查会在临时目录校验发布包；已有完整部署且未指定版本、校验值时，只检查现有部署文件和环境。两种模式均检查 Docker、Compose、项目与数据卷归属，不写入部署文件、本地配置或项目标记，也不启动容器。

### 2. 正式安装

```bash
sudo bash install.sh install --dir /opt/oci-mao --timeout 300
```

首次安装按顺序完成：取得发布包、校验与解压、确认项目及数据卷、准备本地配置、构建镜像、启动服务、检查面板和日志健康端点。`--timeout` 指构建完成后的服务就绪等待时间，不包含下载与构建时间。

默认 Compose 项目名为 `oci-panel`，数据卷为 `oci-panel_panel-data`。首次安装记录项目名，之后运行继续使用同一项目与数据卷。已有 `.env` 会保留。

### 3. 打开面板

在自己的电脑建立 SSH 隧道，替换服务器用户名和地址：

```bash
ssh -N \
  -L 8501:127.0.0.1:8501 \
  -L 8502:127.0.0.1:8502 \
  用户名@服务器地址
```

保持 SSH 连接，在浏览器打开 <http://127.0.0.1:8501>。同时转发 8502，实时日志和终端才能正常工作。

### 4. 创建管理员并添加租户

首次访问创建管理员后，进入“租户配置 → 添加租户”，填写用户 OCID、租户 OCID、API 指纹、区域和私钥。批量导入支持粘贴 INI 配置段并上传对应 PEM 文件。

配置示例中的值需要替换为自己的 OCI 信息：

```ini
[DEFAULT]
user=ocid1.user.oc1..替换为用户OCID
tenancy=ocid1.tenancy.oc1..替换为租户OCID
fingerprint=替换为API密钥指纹
region=ap-sydney-1
key_file=oci_api_key.pem
```

API 公钥须先登记到 OCI 用户，并与私钥和指纹对应。只粘贴私钥正文时，面板会补齐必要的头尾；批量导入时，`key_file` 用来匹配上传文件名。

添加后先检查租户、实例和区域的读取结果，再创建所需任务。账户设置位于“系统设置”，退出登录位于页面右上角。

## 安装包与校验

本版在 Releases 中仅发布 **`OCI-Mao-0.1.2`**，安装和面板更新共用该文件。文件没有扩展名，内容采用 ZIP 格式。安装脚本通过 GitHub Release 资产的 SHA256 摘要校验，也可通过 `--sha256` 显式指定以下 0.1.2 摘要：

```text
4a823af1355a58b9905775ac79259e13ab9ce5c8b2233463676bf499c44a7827
```

原 0.1.0 的校验值仍保留在脚本中，原发布包不变：

```text
bbda50e7f1108cbd610e5020ec46a8006723475db5dca327f41c53a0794bdac1
```

上面的值仅适用于原 0.1.0。其他版本必须具有 GitHub 提供的有效资产摘要，或通过 `--sha256` 显式指定正确的校验值。

也可以手动下载并核对：

```bash
curl -fL --retry 3 -o OCI-Mao-0.1.2 \
  https://github.com/yumengya04/Oci-Mao/releases/download/0.1.2/OCI-Mao-0.1.2
printf '%s  %s\n' \
  4a823af1355a58b9905775ac79259e13ab9ce5c8b2233463676bf499c44a7827 \
  OCI-Mao-0.1.2 | sha256sum -c -
```

把安装包与新下载的 `install.sh` 放在同一目录，再执行快速安装命令。脚本会优先校验并使用可用的本地发布包，无需先手动解压。

包内除 `install.sh`、Docker 部署配置和 README 外，其余应用文件均为原生 `.so` 或二进制资源容器。前端资源与运行配置封装在 `resources.bin`，发布清单封装在 `RELEASE.bin`。不附原始业务 `.py`、生成的 `.c`、构建工具或源码备份。

原生编译和资源封装保护原始源码，但二进制仍可能被逆向分析；浏览器运行页面时取得的 HTML、CSS 和 JavaScript 仍可查看。

## 安装脚本参数

```bash
bash install.sh --help
sudo bash install.sh --dir /opt/oci-mao --check
sudo bash install.sh install --dir /opt/oci-mao --version 0.1.2 --timeout 300
sudo bash install.sh install --dir /opt/oci-mao --project oci-panel
```

| 参数 | 含义 |
| --- | --- |
| `--dir 路径` | 指定部署目录；通常默认 `/opt/oci-mao`，从已解压的完整二进制目录运行时可直接使用该目录 |
| `--version 版本` | 指定 Release 版本，当前默认 `0.1.2`；显式指定时重新校验并安装对应发布包 |
| `--sha256 摘要` | 显式指定安装包的 SHA256，必须与实际内容一致 |
| `--project 名称` | 首次安装指定 Compose 项目名；已有部署沿用原项目名 |
| `--timeout 秒数` | 构建后等待服务就绪的时限，默认 180 秒 |
| `--check` | 只读部署预检查；首次或显式指定版本、摘要时临时校验发布包，不启动服务 |
| `--help`、`-h` | 显示帮助 |

安装目录支持空格。升级和重跑时，请使用原部署目录与原项目名，避免连接到另一份数据卷。

`install` 直接安装或修复，`menu` 打开管理菜单。未指定命令的交互运行也会打开菜单；非交互运行、`--check` 或显式指定版本、摘要时直接执行对应安装流程。

## 日常管理

在部署目录运行，项目名使用首次安装时的名称：

```bash
cd /opt/oci-mao

# 查看服务和近期日志
sudo docker compose -p oci-panel ps
sudo docker compose -p oci-panel logs --tail 100 panel worker logs

# 重启、停止或重新启动
sudo docker compose -p oci-panel restart panel worker logs
sudo docker compose -p oci-panel stop panel worker logs
sudo docker compose -p oci-panel up -d
```

容器配置为 `restart: unless-stopped`。Docker 随系统启动，且容器未被手动停止时，服务器重启后服务会自动恢复。后台任务需要 `worker` 持续运行。

## 终端管理菜单

安装完成后输入 `ocimao` 打开管理菜单；需要 Docker 管理权限时使用 `sudo ocimao`。脚本会记录部署目录和 Compose 项目，重跑时识别已有安装并沿用原配置与数据卷。

```text
== OCI Mao 管理 ==
  1) 查看状态        2) 启动        3) 停止        4) 重启
  5) 查看实时日志    6) 修改配置（含回滚）
  7) 备份            8) 恢复
  9) 升级到最新版   10) 版本信息
 11) 清除Tg绑定    12) 卸载
 13) 解除备份验证锁定
 14) HTTPS 服务状态  15) 恢复原端口访问（停用 HTTPS）
 16) 安装/修复（保留配置和数据卷）
  0) 退出
```

也可直接执行子命令：

```bash
sudo ocimao status
sudo ocimao start
sudo ocimao stop
sudo ocimao restart
sudo ocimao logs
sudo ocimao version
sudo ocimao upgrade
sudo ocimao install
sudo ocimao config
sudo ocimao config --rollback
sudo ocimao backup /var/backups/oci-mao/config.zip
sudo ocimao restore /var/backups/oci-mao/config.zip
```

实时日志按 `Ctrl+C` 结束查看。配置修改会保留原文件，先检查 Compose 配置再应用；应用失败自动恢复原配置。`config --rollback` 恢复最新的本部署配置副本，也可以在其后指定已保存的副本路径。

菜单 16 与 `ocimao install` 使用同一条安装流程：完整目录直接重建并启动，缺少发布文件时下载并校验后修复。修复时优先沿用可读取的已装版本；版本清单也丢失时，可用 `--version` 指定版本，否则使用脚本默认版本。升级到新版本使用菜单 9 或 `ocimao upgrade`。

菜单备份采用面板已有的密码加密配置格式，恢复会保留当前管理员、暂停后台任务并撤销登录会话。备份密码在终端隐藏输入。清除 Telegram 绑定同时关闭 Telegram 验证码登录，之后需重新绑定。备份密码验证连续失败会锁定，菜单 13 可以解除该锁定。

HTTPS 菜单按本部署的实际代理配置和端口映射显示状态；恢复原端口访问只停止本部署的托管代理并恢复记录的连接配置。自行配置在宿主机上的 Nginx 或其他站点代理需单独维护。卸载会要求确认，并保留数据卷、`.env` 和备份。

## 数据、备份与升级

三个服务共享 `panel-data` 命名卷，数据库、加密密钥和运行数据保存在该卷中。不要使用 `docker compose down -v` 做常规重装或升级；它会删除数据卷。

“系统设置 → 系统 → 备份恢复”可创建密码保护的面板配置备份，也可配置 OCI 对象存储或 OSS 定时备份。配置备份与完整数据卷快照用途不同：迁移完整运行数据时，需要同时保留数据库、`secret.key` 和其他卷内容。

安装新版本前先备份。取得新的安装脚本后，使用原 `--dir` 和原 `--project` 执行，按实际已发布的 Release 版本设置 `--version`。已有配置与数据卷会保留；核对任务和服务状态后继续使用。

网页“系统更新”使用固定仓库 `yumengya04/OCI-Mao`，与安装脚本共用 `OCI-Mao-版本` 无后缀发布包，本版通过 GitHub 资产摘要验证。网页自动安装仍需配置独立主机更新执行器；没有执行器时可准备同一个发布包，再使用安装脚本维护。

Release 0.1.2 只上传 `OCI-Mao-0.1.2` 安装包。**Release 标签、包名和包内版本必须一致**，例如标签 `0.1.2` 对应 `OCI-Mao-0.1.2`。

0.1.1 的旧终端管理脚本将原生模块数量固定为 196，而 0.1.2 每个架构包含 199 个模块，因此旧菜单 9 会报“安装包缺少完整原生模块：amd64”，在修改安装目录前退出。旧管理脚本会重复调用自身，需先下载本仓库的新脚本，再执行一次升级修复：

```bash
curl -fL --retry 3 -o /tmp/oci-mao-install.sh \
  https://raw.githubusercontent.com/yumengya04/OCI-Mao/main/install.sh
sudo bash /tmp/oci-mao-install.sh install --version 0.1.2 --timeout 300
```

脚本会读取已有管理状态，沿用原部署目录与 Compose 项目，保留 `.env` 和数据卷，并更新已安装的 `ocimao` 管理脚本。管理状态丢失或需要显式指定部署时，请在第二条命令中补上原 `--dir` 和原 `--project`。原 0.1.0 的网页更新器不识别当前包格式，也请使用上述新脚本升级。

修复完成后，终端 `ocimao upgrade` 和网页更新均可使用同一个版本包。

0.1.1 同时在 Telegram 管理员登录通知中显示账户、登录 IP 和时间，并精简系统设置中的环境信息。登录 IP 取自服务端连接地址；经反向代理或 SSH 隧道访问时，可能显示代理或隧道地址。

## HTTPS 与可选 AI 网关

默认端口绑定宿主机回环地址。使用域名访问时，在服务器配置 HTTPS 反向代理，并同步修改部署目录 `.env` 中的日志地址和允许的 Origin：

```dotenv
COMPOSE_PROJECT_NAME=oci-panel
PANEL_LOG_WS_URL=wss://panel.example.com/ws/logs
PANEL_ALLOWED_ORIGINS=https://panel.example.com
```

Nginx 示例位于二进制资源容器中，可在安装完成后查看：

```bash
cd /opt/oci-mao
sudo docker compose -p oci-panel exec -T panel python -c \
  'import _mao_resources; print(_mao_resources.read_text("deploy/nginx.conf.example"), end="")'
```

按示例转发面板、日志及 WebSocket 路径，设置有效证书，检查 Nginx 配置后重载，并执行 `sudo docker compose -p oci-panel up -d` 应用环境变量。

基础安装包含面板内的 Oracle AI 工作空间。需要独立 AI 网关时，使用包内的可选 Compose 配置：

```bash
cd /opt/oci-mao
sudo docker compose -p oci-panel \
  -f compose.yaml -f deploy/compose.oracle-ai.yaml up -d --build
```

AI 扩展依赖相应租户权限与服务资格。后续维护继续使用两份 Compose 文件；基础安装脚本默认只启动三个基础服务。

## 常见问题

**只有安装脚本，没有 `compose.yaml` 怎么办？** 直接运行本仓库的新安装脚本，它会取得并校验二进制包。仓库根目录只提供 README 与安装脚本；完整部署文件保存在 Releases 安装包中，脚本会下载并解压。

**菜单 9 提示缺少二进制包？** 检查最新正式 Release 的标签与资产名是否对应，例如标签 `0.1.2` 下必须有 `OCI-Mao-0.1.2`，只修改 Release 标题不会修改标签。当前版本已经是最新版时，会提示无需升级；重新安装使用菜单 16。

**菜单 9 提示“安装包缺少完整原生模块：amd64”？** 这是旧管理脚本将数量固定为 196 导致的兼容问题。请执行上文“数据、备份与升级”中的新脚本下载与升级修复命令；原配置与数据卷会保留。

**服务器安装完成，电脑打不开面板？** 先建立同时转发 8501 和 8502 的 SSH 隧道，再访问本机的 `http://127.0.0.1:8501`；域名访问需要配置反向代理。

**安装提示缺少 Docker、Compose 或权限不足？** 按安装前准备补齐环境。使用 `sudo` 时确认 `sudo docker info` 成功，Compose 必须支持 `docker compose` 命令。

**下载或镜像构建失败？** 检查服务器到 GitHub、镜像仓库和 Python 包源的连接。脚本返回非零退出码，修正后使用原目录和项目名重跑。

**健康检查超时？** 在部署目录运行 `sudo docker compose -p oci-panel logs --tail 100 panel worker logs`，按失败服务排查；启动较慢时可提高 `--timeout`。

## 第三方许可

项目闭源说明和第三方许可保存在发布包的二进制资源容器内。安装后可查看：

```bash
cd /opt/oci-mao
sudo docker compose -p oci-panel exec -T panel python -c \
  'import _mao_resources; print(_mao_resources.read_text("LICENSE.txt")); print(_mao_resources.read_text("THIRD_PARTY_NOTICES.md"))'
```

xterm.js、Cython 及其他运行依赖的许可和版权声明继续适用；本项目的闭源分发说明不改变第三方组件的许可证。
