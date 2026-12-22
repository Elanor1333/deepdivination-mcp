# DeepDivination MCP & Skill

[中文说明](#中文说明) · [English](#english) · [SKILL.md](skills/deepdivination/SKILL.md)

## 中文说明

DeepDivination 是中占、印占与西占的术数研究工具。这个仓库提供 AI Skill 说明，帮助 AI 在用户授权的范围内选择正确的排盘、研究和档案工具。

**网站 WebMCP：是否开放须以当前正式页面的实际功能为准。**  
**本机 MCP：[公开预览版 v0.1.0-preview.1](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.1) 已发布。本仓库的 Skill 不等于安装计算引擎。**

### 两种接入方式

| | 网站 WebMCP | 本机 MCP（stdio） |
| --- | --- | --- |
| 运行位置 | 用户授权的 DeepDivination 浏览器页面 | 用户设备上的本地进程 |
| 接入条件 | 浏览器及 AI 客户端支持网站工具发现；用户在网站完成授权 | 已取得并安装经审核的本机运行包；客户端支持 stdio |
| 档案 | 以网站授权范围为准 | 游客手填资料；连接账号后可读取获授权的云档案 |
| 工具目录 | 以当前浏览器实际注册的工具为准 | 14 项基础计算；授权后可能新增建档和四大分析，最多 19 项 |
| 联网 | 使用网站 | 访客排盘本地执行；账号授权、云档案读取、权益确认及建档需要联网 |

### 网站 WebMCP（当前页面提供时）

1. 打开 [DeepDivination 官网](https://www.deepdivination.com/)。
2. 在支持 WebMCP 工具发现的浏览器和 AI 客户端中，进入网站的「系统设置 → WebMCP」。
3. 由你本人完成登录及授权（如系统要求），选择允许访问的档案和工具。建议首次只授权需要的档案。
4. 保持同一获授权的站点页面，由 AI 客户端发现实际可用的工具，再提出排盘或研究问题。

如果正式页面没有 WebMCP 设置或未注册网站工具，不代表它已经开放 WebMCP：网站普通 AI 助手与账号 OAuth 连接并不是浏览器 WebMCP。不要改用受限测试站、其他账号或隐藏接口绕过。若 AI 客户端只能打开网页，却不能发现页面实际注册的工具，也不代表它已接入 WebMCP。浏览器工具数量取决于当前注册、权限及设置，**不适用本机 MCP 的 14–19 项数量**。

网站可用时，可通过真实注册的 `query_user_profiles` 等工具定位授权档案。AI 不应读取无关档案、扩大授权、默默建档，或绕过浏览器权限。

### 本机 MCP

从[本次发行](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.1)下载 `deepdivination-native-mcp-0.1.0-preview.1.tgz` 和 `SHA256SUMS`。需要 Node.js 22.13+（完整 ICU）；在下载目录运行：

```sh
shasum -a 256 -c SHA256SUMS
npm install -g --ignore-scripts --registry=https://registry.npmjs.org ./deepdivination-native-mcp-0.1.0-preview.1.tgz
deepdivination verify
command -v deepdivination
```

Linux 可用 `sha256sum -c SHA256SUMS`。校验码用于检查内容完整性，不是发布者签名。首次安装会从官方 npm 获取独立依赖 `astronomy-engine@2.1.19`，它不在本压缩包内。若已有获准使用的官方原始依赖包，可完全离线安装：

```sh
npm install -g --offline --ignore-scripts ./astronomy-engine-2.1.19.tgz ./deepdivination-native-mcp-0.1.0-preview.1.tgz
```

在 Codex、Claude Code 等支持 stdio 的客户端中，将上述绝对路径设为启动命令，参数为 `mcp`。仅使用游客模式时可以设置 `DD_NATIVE_GUEST=1`。如需账号档案，移除此设置、运行 `deepdivination login`，本人在浏览器确认所需权限。

**本版范围：** 须提供 IANA 时区或明确 UTC 偏移；不附带未获再分发许可的恒星/Paran 资料、现代易经释义和奇门格局表。奇门基础排盘可用；涉及奇门条件或已移除恒星数据的分析不执行，不能把缺数据当作没有命中。

安装并启用本机运行包后，游客模式提供 14 个专业工具，覆盖印占、西占、八字、紫微、奇门。连接普通账号后，可依获授权的档案范围、建档权限和网站各项实际业务权益增加 `create_user_profile`、`run_natal_analysis`、`run_single_profile_analysis`、`run_event_analysis` 和 `run_astro_search` 中的获准工具，总计最多 19 个；没有额外权限时仍可能保持 14 个。

账号连接服务见 [本机应用连接与管理](https://www.deepdivination.com/native/)；该页面用于说明和管理 OAuth 连接，不是远程 MCP 地址。

### AI Skill

阅读 [skills/deepdivination/SKILL.md](skills/deepdivination/SKILL.md)。如果你的 AI 客户端支持 Skill，可以按该客户端的 Skill 文档使用这份说明；仍需独立建立网站 WebMCP 或本机 MCP 工具连接。Skill 本身不执行排盘。

本地计算不等于 AI 对话完全离线；使用云端 AI 时，聊天输入与工具返回可能由模型服务处理。术数结果适用于象征性研究和自我观察，不是科学预测或高风险决策依据。

## English

DeepDivination is a research platform for Chinese, Indian and Western astrology. The source tree contains the AI Skill and connection guide; the compiled local runtime is distributed separately through GitHub Releases.

**Website WebMCP: use it only if it is provided by the current official page and supported by your browser/client.**  
**Local MCP: [v0.1.0-preview.1 is available](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.1).**

### Website WebMCP (when offered)

1. Open the [official website](https://www.deepdivination.com/) in a browser and AI client that support website tool discovery.
2. Open System Settings → WebMCP. Complete any required sign-in and personally authorize the profile scope and tools.
3. Discover and call only the tools actually registered in that same authorized tab and session. If no tools appear, check client support and website permissions.

If the official site does not display WebMCP settings or register website tools, do not claim it is already connected. The ordinary website AI assistant and the account OAuth service are not evidence of WebMCP availability. Do not bypass a restricted testing environment or use hidden APIs. The browser catalog has its own tool names, schemas and authorization. It is not limited to the local 14–19 catalog. Browsing a site is not the same as invoking its WebMCP tools.

### Local MCP (stdio)

The local design uses a process on the user's device, for compatible desktop MCP clients such as Codex or Claude Code. Guest calculations use temporary dates, coordinates and time zones. The fourteen basic chart tools span five systems; connected-account tools may add profile creation and four eligible analyses (up to nineteen tools in total). Cloud profile access, entitlement verification and creation require network access. Local computation does not make a cloud AI conversation offline.

The [local app connection management page](https://www.deepdivination.com/native/) explains or manages account authorization. It is not a remote calculation MCP URL or an installation package. Do not enter this URL as a replacement for a local stdio runtime. Download the archive and SHA256SUMS from the [official preview release](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.1). Use the install and verification commands above (Node.js 22.13+ with full ICU). The normal first install fetches the exact external dependency `astronomy-engine@2.1.19` from the official npm registry. For offline installation, supply your own authorized upstream tarball as shown above. Configure your host with the installed executable path and argument `mcp`; set `DD_NATIVE_GUEST=1` to force guest mode. To connect your account, remove that setting and run `deepdivination login`. The preview requires an explicit timezone or UTC offset. Restricted fixed-star/Paran sources, modern I Ching commentary and unverified Qi Men pattern data are omitted. Mechanical Qi Men charts remain available; analyses depending on omitted star data or Qi Men conditions are explicitly unsupported.

### Skill and tool reference

See [skills/deepdivination/SKILL.md](skills/deepdivination/SKILL.md) for exact tool names, parameter examples, entry-point selection and consent boundaries. Follow your client's own documented Skill loading process. The active host's actual tool schema is authoritative.

Astrological and numerological interpretations are symbolic research, not established scientific predictions or a basis for high-stakes decisions.
