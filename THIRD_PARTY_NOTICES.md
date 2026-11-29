# 第三方组件说明

OCI-Mao 采用闭源分发；第三方组件按其原许可证使用，本项目的分发说明不覆盖这些许可证。

## 安装包内的组件

WebSSH 使用 xterm.js 及其 fit、web-links、webgl 插件。安装包保留原始 MIT 许可文件 [assets/webssh/xterm-LICENSE](assets/webssh/xterm-LICENSE)，包含作者版权声明和许可全文。

业务模块由 Cython 编译，包含生成的运行支持代码。Cython 的原始许可声明保留在 [assets/licenses/Cython-LICENSE.txt](assets/licenses/Cython-LICENSE.txt)，Apache 2.0 许可全文保留在同目录。构建工具和生成的 C 源文件不随安装包分发。

## 安装时取得的依赖

Docker 构建从 Python 镜像仓库和 Python 包源获取运行环境及 `requirements.txt` 中的依赖。私有 ZIP 不打包主机的虚拟环境或已安装依赖。

这些依赖包括 Streamlit、OCI SDK、cryptography、Starlette、Uvicorn、websockets、Paramiko、PySocks、psutil、passlib、requests、urllib3、oss2、pyzipper、certifi、filelock 和 Pillow。具体版本、版权、许可证和 NOTICE 以安装时取得的分发包及其元数据为准；不得因为 OCI-Mao 闭源而移除依赖自带的许可文件。

例如，Paramiko 使用 LGPL 许可，certifi 使用 MPL 许可；它们与本项目代码分别适用自己的条款。若进一步分发预构建镜像、修改过的第三方组件或其他依赖副本，应随对应工件保留原许可和通知，并按各组件条款提供所需材料。
