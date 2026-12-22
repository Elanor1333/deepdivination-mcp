<p align="center">
  <a href="https://www.deepdivination.com/"><img src="https://www.deepdivination.com/favicon.svg" width="64" height="64" alt="DeepDivination"></a>
</p>

<h1 align="center">DeepDivination Local MCP &amp; Skill</h1>

<p align="center">
  <a href="README.md">English</a> · <strong>简体中文</strong> · <a href="skills/deepdivination/SKILL.md">SKILL.md</a>
</p>

DeepDivination 是中占、印占与西占的术数研究工具。本仓库只提供在用户设备本地运行的 MCP 和 AI Skill。

**[获取 preview.4](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.4)** · 本机计算、可选账号连接、Mac 桌面宿主一次安装。

## 直接使用仓库链接

把本仓库链接和需要计算的命盘资料发给本机 AI，要求它读取 [SKILL.md](skills/deepdivination/SKILL.md) 并直接调用 MCP。Skill 会要求 AI 优先使用实际已注册的专业工具，工具缺失时才经你批准完成一次安装。

## Mac 快速开始

在本机执行的 Codex 会话中对 AI 说：

> 帮我从 DeepDivination 官方 GitHub 发行页安装 preview.4 本机 MCP。下载 macOS 安装器和校验文件，确认校验通过后向我请求批准，一次安装计算引擎、Skill 和插件注册。

也可以从[发行页](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.4)下载 `install-deepdivination-macos.command` 和 `INSTALLER-SHA256SUMS`，在存放这两个文件的目录以普通用户运行一次：

```sh
shasum -a 256 -c INSTALLER-SHA256SUMS && /bin/sh ./install-deepdivination-macos.command
```

安装器从官方来源获取并校验固定版本的运行环境和依赖，一次准备专业计算引擎、Skill 和桌面插件注册，不需要自己安装 npm、复制 Skill 或添加 MCP。安装不会自动连接账号。不使用 sudo。这是 shell 安装器，不是经过 Apple 签名和公证的 macOS 安装包；校验码用于检查内容完整性，不是发布者数字签名。

**安装完成后新开一个本机会话**，请 AI 列出 DeepDivination 的工具。不要重复注册另一个同名 MCP 或复制另一份 Skill。仅手填出生资料的排盘无需连接账号。

已在 Apple Silicon Mac 的 Codex CLI 0.175 与 ChatGPT 桌面内置本地引擎 0.179 验证。Intel 运行环境的官方归档已校验，但未在 Intel 真机测试，ChatGPT 桌面插件完整 UI 也尚未独立验收。无法执行程序的纯聊天环境不能运行 stdio MCP；但如果 AI 自己具备获准使用的云电脑，本机不可用时可以在云电脑运行同一 MCP 程序并以游客方式计算，不会转移 Mac 账号凭据。本发布不是正式插件商店上架，也不是远程 MCP 地址。

## 连接或恢复账号

对 AI 说：**「连接我的 DeepDivination 账号，把授权链接给我。」** 尚未连接时，点击工具返回的限时官网链接，在同一台 Mac 登录或注册、选择允许读取的档案及是否允许建档，再确认授权。

如果连接中断，请同一个已注册的本机 MCP 检查实际连接状态。旧授权被明确拒绝时，可以主动让 AI 重新授权并发链接；已有效连接无需新链接，临时无法核验不等于已退出账号。不要分享回调地址或凭据。[连接管理页面](https://www.deepdivination.com/native/oauth/connections)用于查看当前网站账号的已有授权，不能替代新授权链接。

## 可以使用的工具

14 个专业排盘工具覆盖印占、西占、八字、紫微、奇门。获得云端档案授权且网站权益允许时，另有建档 `create_user_profile` 和四大分析：`run_natal_analysis`、`run_single_profile_analysis`、`run_event_analysis`、`run_astro_search`。默认另有独立的账号连接工具 `connect_account`，合计 15–20 个；显式设置 `DD_NATIVE_GUEST=1` 的强制离线模式只有 14 个专业工具。

## 独立手动安装

如果使用其它支持本机 stdio 的客户端，从发行页取得对应版本 .tgz 和 `SHA256SUMS`。需要支持的 Node.js 版本、完整 ICU 和匹配的时区数据，并通过自检：

```sh
shasum -a 256 -c SHA256SUMS
npm install -g --ignore-scripts --registry=https://registry.npmjs.org ./deepdivination-native-mcp-0.1.0-preview.4.tgz
deepdivination verify
```

Linux 可使用 `sha256sum -c SHA256SUMS`。首次安装从官方 npm 单独获取固定依赖 `astronomy-engine@2.1.19`（不随包重分发）；已有获准使用的官方依赖原始包时可对两个归档执行离线 npm 安装。对于单独安装的运行包，在桌面客户端配置可执行文件的绝对路径与唯一参数 `mcp`。只在未通过安装器注册过时，Codex 可用：

```sh
codex mcp add deepdivination -- "$(command -v deepdivination)" mcp
codex mcp get deepdivination
```

Linux 仍使用原有 `deepdivination login` 流程；Windows 仅游客模式。不要把受限沙箱中的临时命令当作已注册的桌面进程。

## AI Skill 与范围

[SKILL.md](skills/deepdivination/SKILL.md) 包含工具名称、参数示例及账号恢复与授权规则。Skill 本身不执行排盘，以宿主实际发现的工具及参数为准。

安装后游客排盘在本机完成；账号授权、云档案、权益确认与建档需联网，云端 AI 可能处理聊天输入与工具结果。须提供 IANA 时区或明确 UTC 偏移。不附带未获再分发许可的恒星/Paran 资料、现代易经释义及奇门格局表；奇门机械排盘仍可用，依赖缺失资料的分析不会执行。结果用于象征性研究和自我观察，不是科学预测或高风险决策依据。
