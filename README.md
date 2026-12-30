# seenzus Gateway 安装包 / Downloads

[最新正式版 / Latest stable release](https://github.com/neuron-future/seenzus-gateway-releases/releases/latest) · [历史版本与发行说明 / Release history](https://github.com/neuron-future/seenzus-gateway-releases/releases) · [源码与使用指南 / Source and guides](https://github.com/neuron-future/seenzus-gateway)

## [v0.4.0](https://github.com/neuron-future/seenzus-gateway-releases/releases/tag/v0.4.0) · [问题反馈](https://github.com/neuron-future/seenzus-gateway-releases/issues)

## 推荐安装方式 · 四平台 CLI ZIP + Agent-First

[Windows x64](https://github.com/neuron-future/seenzus-gateway-releases/releases/download/v0.4.0/seenzus-gateway-0.4.0-windows-amd64.zip) · [macOS Apple Silicon](https://github.com/neuron-future/seenzus-gateway-releases/releases/download/v0.4.0/seenzus-gateway-0.4.0-darwin-arm64.zip) · [Linux x64](https://github.com/neuron-future/seenzus-gateway-releases/releases/download/v0.4.0/seenzus-gateway-0.4.0-linux-amd64.zip) · [Linux ARM64](https://github.com/neuron-future/seenzus-gateway-releases/releases/download/v0.4.0/seenzus-gateway-0.4.0-linux-arm64.zip)

启动 Docker 和 Compose，把下方首次安装请求交给支持本机命令和 MCP 的 AI 助手。助手应先检查已有安装，再使用同版 [SHA256SUMS.txt](https://github.com/neuron-future/seenzus-gateway-releases/releases/download/v0.4.0/SHA256SUMS.txt) 校验 CLI ZIP，解压后按包内指南预演，等你确认再安装。已安装用户请保留原包、数据与安装回执，先看包内 `docs/INSTALL.md` 的升级和回退步骤。

## 兼容桌面一键安装包

- [macOS Apple Silicon](https://github.com/neuron-future/seenzus-gateway-releases/releases/download/v0.4.0/seenzus-gateway-0.4.0-darwin-arm64-setup.zip) · [SHA-256](https://github.com/neuron-future/seenzus-gateway-releases/releases/download/v0.4.0/seenzus-gateway-0.4.0-darwin-arm64-setup.zip.sha256)
- [Windows x64](https://github.com/neuron-future/seenzus-gateway-releases/releases/download/v0.4.0/seenzus-gateway-0.4.0-windows-amd64-setup.zip) · [SHA-256](https://github.com/neuron-future/seenzus-gateway-releases/releases/download/v0.4.0/seenzus-gateway-0.4.0-windows-amd64-setup.zip.sha256)

仅支持 Apple Silicon 和 Windows x64。需先安装 Docker 和 Compose，启动 Docker，确认 `docker compose version` 可用，再在安装所用的 Docker 环境执行以下命令，提前拉取匹配摘要的镜像。按对应的 `.zip.sha256` 校验安装包。免 Docker 原生运行包后续单独上架。Intel Mac 不在官方支持矩阵内。

```sh
docker pull ghcr.io/neuron-future/seenzus-gateway-engine@sha256:623bad151e252776fe16466d1b9d3d3373865868878df1505913cb95d6e5a268
```

[引擎对应源码与许可证资料](https://github.com/neuron-future/seenzus-gateway-releases/releases/tag/engine-sources-v0.4.0) · [签名 OTA 清单](https://github.com/neuron-future/seenzus-gateway-releases/releases/download/v0.4.0/manifest.json) · [Ed25519 签名](https://github.com/neuron-future/seenzus-gateway-releases/releases/download/v0.4.0/manifest.json.sig) · [Debian 包清单](https://github.com/neuron-future/seenzus-gateway-releases/releases/download/v0.4.0/engine-debian-packages.tsv)

## 首次安装

在要安装的电脑上启动 Docker 和 Compose，使用能运行本机命令并支持 MCP 的 AI 助手。支持 Windows x64、macOS Apple 芯片、Linux x64 和 Linux ARM64。macOS 尚未在原生系统实测。已安装用户请保留原数据、原包和收据，先看[升级与换包说明](https://github.com/neuron-future/seenzus-gateway/blob/main/docs/INSTALL.md)。

将以下请求复制给自己的助手。

```text
请帮我首次安装 seenzus Gateway。先检查本机条件，发现旧安装就停下。问我选用哪个 MCP 客户端、允许配置还是只读。
锁定 https://github.com/neuron-future/seenzus-gateway-releases/releases/latest 跳转到的正式标签，确认是 v0.4.0 或更高版本后再继续。阅读发行说明，用同版 SHA256SUMS.txt 校验平台 ZIP 后再解压，按包内说明预演，等我确认再安装。
重登并重启客户端后我会说「继续设置 seenzus Gateway」。请通过 MCP 核对目标、权限和就绪状态，不要重装。首次就绪后只问一次「独立使用 Gateway / 连接 seenzus」。
请带我接入首台设备。授权由我在本机页面完成，不索取密码。我说「好了」后请复读新增设备、状态、单位和时间戳，核对一次真实变化。
```

只选同一正式标签的安装 ZIP 和外部校验文件。请勿使用自动生成的源码包。若国内网络下载超时，可从可信网络获取同版文件，在目标机对照独立核实的官方摘要校验。缺文件、摘要不符或权限不足时停止，不覆盖旧安装。保留完整解压目录供卸载和回退时核验。

## First installation

Start Docker and Compose on the target computer. Select the ZIP matching Windows x64, Apple silicon macOS, Linux x64 or Linux ARM64. Native macOS testing is pending. Avoid the generated source archives. Keep the extracted directory. [Existing installations and recovery](https://github.com/neuron-future/seenzus-gateway/blob/main/docs/INSTALL.md#replacing-a-personal-installation) require separate checks.

```text
Install seenzus Gateway on this computer. Check prerequisites, stop if already installed and ask for my MCP client and access level.
Pin https://github.com/neuron-future/seenzus-gateway-releases/releases/latest to one stable tag. Confirm v0.4.0 or later before proceeding. Review the notes, verify the platform ZIP with that tag’s SHA256SUMS.txt, then extract, preview and wait for approval.
When I say “Continue setting up seenzus Gateway” after signing back in and restarting, check MCP target, access and health without reinstalling. Ask once whether to use Gateway independently or connect seenzus.
Guide me through my first device. I’ll authorize locally. Never ask for passwords. When I return, check new devices, state, unit and timestamp, then verify a real change.
```

Desktop compatibility installers require Docker with Compose and the exact image pulled in advance using the command above. Verify the matching `.zip.sha256`. Docker-free native runtimes will ship separately. Intel Macs are outside the supported platform list.
