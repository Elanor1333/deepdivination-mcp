<p align="center">
  <a href="https://www.deepdivination.com/"><img src="https://www.deepdivination.com/favicon.svg" width="64" height="64" alt="DeepDivination"></a>
</p>

<h1 align="center">DeepDivination Local MCP &amp; Skill</h1>

<p align="center">
  <a href="README.md">English</a> · <strong>简体中文</strong> · <a href="skills/deepdivination/SKILL.md">SKILL.md</a>
</p>

DeepDivination 是中占、印占与西占的术数研究工具。本仓库只提供可在用户电脑或 AI 自己获准使用的云电脑上运行的 stdio MCP 和 AI Skill。

**[获取 preview.15 预发布版](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.15)** · 本机计算、优先官网账号连接、Mac 桌面宿主一次安装。

**安装与升级先查官方来源。** 从[官方仓库](https://github.com/Elanor1333/deepdivination-mcp)和[全部发行](https://github.com/Elanor1333/deepdivination-mcp/releases)尊重用户明确指定的版本，否则按版本选择最新适用、已发布的非草稿发行（包含预发布）；本说明对应已发布的 [preview.15](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.15)。`/releases/latest` 返回 404 不代表没有可用发行。核对同版 `SHA256SUMS`（macOS 安装器使用同版 `INSTALLER-SHA256SUMS`），不得沿用旧校验值。已安装版本不会自动升级，升级时先看官方仓库当前说明；普通排盘优先使用已经注册且兼容的工具。

**运行环境的两个门槛。** preview.15 要求 Node `>=22.13`，并在 MCP 启动时要求 IANA 时区数据恰为 `2026e`。执行 `node -v`、`node -p process.versions.icu`、`node -p process.versions.tz` 诊断，不能仅因 Node 22 就判定不兼容。`deepdivination verify` 校验包及依赖的完整性，不代表运行时能启动。已验收官方 Node 24.24.0（ICU 78.3、时区数据 2026e）；确有必要且环境允许时，从 https://nodejs.org/dist/v24.24.0/ 取得与系统和架构匹配的归档及 `SHASUMS256.txt`，校验归档 SHA-256 和解压后版本，只在私有任务目录使用该绝对路径，不强制全局安装、不提权、不改信任策略。使用同一已验证的 Node 启动真实游客 MCP，经 stdio 执行 `initialize`、`tools/list` 并以 `tools/call` 完成合成游客排盘（例如 `time_zone: "+00:00"`），才确认可以使用。若无法访问 GitHub、npm、Node 官方来源或执行子进程，指出实际缺口；获准时可用原始官方归档及匹配校验文件的授权文件传输。不绕过限制，不编造命盘。

**preview.15：** 优先使用独立官网账号连接器 `https://www.deepdivination.com/account/mcp`，在兼容客户端实际发现正式站入口且本人明确授权后使用。计算仍在本机或获准使用的 AI 云电脑完成，官网账号连接器不代算。原传统 Native 账号授权与离线游客排盘独立保留。

**站点兼容性需独立确认。** 新增账号/网站功能在对应正式服务独立升级并验收前视为测试站预发布。仅在明确获准时使用官网测试账号连接器 `https://test.deepdivination.com/account/mcp`、同源的 `DD_NATIVE_ORIGIN=https://test.deepdivination.com`；云模式不需要独立设备授权。不能因升级本地包推定正式站已升级。

历史发行：[preview.14](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.14) · [preview.13](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.13) · [preview.12](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.12) · [preview.11](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.11) · [preview.10](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.10) · [preview.9](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.9) · [preview.8](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.8) · [preview.7](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.7) · [preview.6](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.6) · [preview.5](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.5) · [preview.4](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.4)。原下载文件和校验值保持不变。

## 批量逐人评分（preview.15 新功能）

同一套完整评分条件给多人分别评分，准备与执行均支持最多60条。调用同一个 `run_single_profile_analysis`：使用 `version: "uap/1"`、`operation: "execute"`、`analysisKind: "score"`、原有评分模式 `scoringMode` 及 `batch.source`（全部、分组、明确授权档案ID或临时出生资料），不填写 `profileId` 或 `logic`。同一原生算法逐人、逐计分目标独立计算，不逐档读取出生资料、重复授权或拆分规则拼分。

```json
{"version":"uap/1","operation":"execute","analysisKind":"score","scoringMode":"planet","batch":{"source":{"kind":"group","group":"B"}},"conditions":[{"ref":"moon7","tech":"vedic","point":"Moon","house":"7","placementScore":{"match":1,"miss":0}}]}
```

准备仅验证未绑定的配置，不计算、不保存；分布仍为单人并可用 AND/OR。一次官网桥接授权与执行，运行时用同一工具的 status，结果按原 request_id / resultRef 读取数值及必要详情。未观察不是零分，复杂任务仍受独立预算限制；默认全部、分组不纳入历史档案包副本。原权限与权益不变，旧版运行时或账号连接器以实际发现的参数为准。详见 [SKILL.md](skills/deepdivination/SKILL.md)。

## 直接使用仓库链接

把本仓库链接和需要计算的命盘资料发给 AI，要求它读取 [SKILL.md](skills/deepdivination/SKILL.md) 并直接调用 MCP。对于游客排盘，AI 应在当前对话完成计算：优先调用已经可用的专业工具；工具缺失时，在用户电脑上获准写入的任务目录临时运行经过校验的官方 stdio MCP；本机确实无法执行时，再使用获准的 AI 云电脑。三条路径均实际调用同一个专业 MCP。

**游客排盘不以永久安装、全局注册、账号登录或新建对话为前提。** AI 应在权限允许的范围内自行处理临时运行环境和工具调用，确实无法继续时才请用户操作。

**只有手机聊天、没有可运行本地 MCP 的宿主？** 直接打开[DeepDivination 手机网页版](https://www.deepdivination.com/)。缺少运行环境不是未购买权益，无须重复安装、授权或付费。

## 有趣的玩法

把[仓库链接](https://github.com/Elanor1333/deepdivination-mcp)发给 AI，请它遵循 [SKILL.md](skills/deepdivination/SKILL.md)，然后任选一个提示词试试。

### 🎬 巨星的命盘有什么共同特征？

> 对比 Taylor Swift、Beyoncé 和 Lady Gaga 的八字、西占及印占命盘，研究她们有哪些共同的事业与创作配置，又有什么各自独特的星象。仅使用已授权档案或经过查证的出生资料，注明无法确认的出生时间。

### ⚔️ 历史上的联盟与较量

> 对比丘吉尔和罗斯福的本命盘与关系盘，结合有史料依据的合作与分歧事件，探索两人的命盘结构与历史事件之间的象征性对应，不猜测他们的私人动机。

### 🏆 寻找成功人士的共同星象

> 从我授权的企业家档案中，找出反复出现的行星落座、宫位与相位，和适当的对照样本比较出现频率，并展示样本数量和数据覆盖情况。

### 🎭 追踪一位演员的人生转折点

> 从我授权的档案中选一位演员，结合其有记录的出道、走红、获奖时间，研究对应的大运、行运及推进盘。展示实际盘面数据，区分观察结果与解读。

### 🌍 如果我搬去另一座城市？

> 用我的出生资料比较东京、纽约和伦敦的星旅及迁移盘，列出各地附近的行星线与距离，探索不同城市在星图中对应的象征主题。

### 🔭 天空寻宝

> 使用我授权的命盘，搜索未来两年木星与土星形成三合相位的时间，返回准确日期及对应星象。如果超过工具支持的检索范围，说明如何缩小范围。

### 🧬 同一天出生，却有不同的命盘

> 计算两位虚构女性的命盘：她们都出生在上海，日期均为2000年1月1日，一个上午08:00出生，另一个晚上20:00出生。对比八字、西占、印占和紫微分别发生了什么变化。

游客可以使用临时出生资料开始体验。涉及云端档案、事件时间轴和专业分析的玩法，需要账号授权及相应权益。这些示例用于观察和探索，不代表自带名人档案、出生时间已经证实，或星象可以保证现实中的成功。

## Mac 可选长期安装

在本机执行的 Codex 会话中对 AI 说：

> 帮我从 DeepDivination 官方 GitHub 发行页安装 preview.15 预发布版本机 MCP。下载 macOS 安装器和校验文件，确认校验通过后向我请求批准，一次安装计算引擎、Skill 和插件注册。

也可以从[预发布发行页](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.15)下载 `install-deepdivination-macos.command` 和 `INSTALLER-SHA256SUMS`，在存放这两个文件的目录以普通用户运行一次：

```sh
shasum -a 256 -c INSTALLER-SHA256SUMS && /bin/sh ./install-deepdivination-macos.command
```

安装器从官方来源获取并校验固定版本的运行环境和依赖，一次准备专业计算引擎、Skill 和桌面插件注册，不需要自己安装 npm、复制 Skill 或添加 MCP。安装不会自动连接账号。不使用 sudo。这是 shell 安装器，不是经过 Apple 签名和公证的 macOS 安装包；校验码用于检查内容完整性，不是发布者数字签名。

长期安装后，后续会话可按需要重新加载宿主工具。如果当前会话无法重新加载，AI 仍应按 Skill 的任务级临时运行方式完成当前游客排盘。不要重复注册另一个同名 MCP 或复制另一份 Skill。仅手填出生资料的排盘无需连接账号。

已在 Apple Silicon Mac 的 Codex CLI 0.175.0 与 ChatGPT 桌面内置本地引擎 0.180.0-alpha.5.1 验证。Intel 运行环境的官方归档已校验，但未在 Intel 真机测试，ChatGPT 桌面插件完整 UI 也尚未独立验收。无法执行程序的纯聊天环境不能运行 stdio MCP；但如果 AI 自己具备获准使用的云电脑，本机不可用时可以在云电脑运行同一 MCP 程序并以游客方式计算，不会转移 Mac 账号凭据。本机计算包并非正式插件商店上架或远程计算地址，官网账号连接器另行提供。

## 优先通过官网连接账号

1. 在支持远程 MCP 与 OAuth 的客户端添加官网账号连接器：`https://www.deepdivination.com/account/mcp`。核实实际正式站入口后，在浏览器确认页面登录正确的普通网站账号并由本人批准。读取范围明确为当前和今后同步的全部档案；事件正文、预设、官方知识、新建、编辑、回收站、归档、委派本地分析及已注册模块读取（若实际提供）等独立权限需按需明确选择，旧授权不会静默扩大。
2. 在获准使用的 AI 云电脑上，将原已注册 Native MCP 的进程环境变量明确设置为 `DD_NATIVE_ACCOUNT_MODE=cloud`，重启该宿主。命令仍是 `deepdivination mcp`，例如：

```json
{"mcpServers":{"deepdivination":{"command":"/absolute/path/to/deepdivination","args":["mcp"],"env":{"DD_NATIVE_ACCOUNT_MODE":"cloud"}}}}
```

3. 云档案查询、管理等由官网账号连接器负责。需要专业分析时，本地 `prepare_local_analysis` 针对明确的原分析参数生成短时签名公开挑战；传给已授权官网连接器的 `authorize_local_analysis`，收到真实批准的请求 ID 和 nonce 后，在同一原分析工具附加 `local_authorization` 执行，分页则继续使用同一请求 ID 和结果引用。计算在本地完成，**不需要再走传统本机账号登录**。不得复制或传递 OAuth 令牌、浏览器 Cookie 或私钥。

官网账号持续授权至本人撤销，仍实时受账号、同步、范围和权益限制。每次本地分析的临时私钥只存在于发起任务的进程，旧任务不能跨进程或虚拟机复用。官网已有授权不代表任何 AI 宿主必然能在虚拟机重建后保留注册、账号连接或任务状态；不得自动换站、切账号或改模式。若连接或证明失败，先说明实际阻碍，不能自动另走旧登录或建议购买。

### 可选传统 Native 账户连接或恢复

仅当本人明确选择传统模式，或确认当前客户端无法使用官网连接器且本人同意，才走独立传统设备授权。对 AI 说：**「连接我的 DeepDivination 账号，把授权链接给我。」** 尚未连接时，让安装在 Mac 或获准使用的独立 Linux 云电脑上的 MCP 返回限时官网链接和核对码。手机或另一台可信设备打开官网链接，核对与对话一致的代码，登录或注册、选择允许读取的档案及是否允许建档，再亲自确认授权。回到原 MCP 查询连接状态；手机不跳回 localhost，也不需要电脑和手机处于同一网络。

如果连接中断，请同一个已注册的本机 MCP 检查实际连接状态。旧授权被明确拒绝时，可以主动让 AI 重新授权并发链接；已有效连接无需新链接，临时无法核验不等于已退出账号。不要分享回调地址或凭据。[连接管理页面](https://www.deepdivination.com/native/oauth/connections)用于查看当前网站账号的已有授权，不能替代新授权链接。

macOS 钥匙串或 Linux Secret Service 可以安全持久化凭据；个人隔离 Linux 云电脑若无安全系统凭据库，可明确配置 `DD_NATIVE_CREDENTIAL_MODE=session`，仅在该 MCP 进程内存中保存，退出后须重新授权。旧 preview.4/.5 仍走同机回调，以它们实际发现的功能为准。不得把登录验证码、回调或令牌交给 Agent。

**持续授权（自 preview.7 起）。** 用户在官网亲自确认持续授权后，有效期至主动撤销；普通网站退出及浏览器登录会话到期不再自动撤销。账号状态、同步、档案范围、新建权限与功能权益仍会检查。工具实际返回 `authorization_duration: "until_revoked"` 才确认持续授权，旧授权不会自动升级。可以在官网「个人账号 → MCP 授权管理」弹窗内查看和撤销。

传统 Native 模式下，云电脑、云浏览器应保留同一个已注册的 MCP、可访问的安全私有凭据库和持久状态，先通过 `status` 核实 `credential_storage`、`credential_persistence`，不要反复新授权。Mac 钥匙串或 Linux Secret Service 要求同一安全账号及凭据库；容器重建还需原私有持久状态及锁空间。无安全凭据库而显式使用会话模式时，进程重启确实需要重新授权。不要将凭据写入普通文件、环境变量、聊天或安装配置。

## 可以使用的工具

Preview.15 游客模式提供 **19 个专业计算工具**，覆盖印占、西占、八字、紫微、奇门、人类图与六爻。显式云模式提供 **24 项本地工具**（19 项离线计算、四大需证明的分析与独立 `prepare_local_analysis`）。默认传统模式初始发现 **27 个工具**（19 个游客计算、7 个账号业务、1 个 `connect_account`）；独立授权后最多 **32 个**。独立官网账号连接器在兼容服务并独立取得模块读取授权时另有最多 **10 项账号工具**（无该授权则最多9项）：查询、新建、编辑、回收站、归档、预设、官方知识、分析能力、本地分析授权及注册模块，不执行排盘或分析。目录可见不表示已授权或已购买；显式 `DD_NATIVE_GUEST=1` 完全离线，只提供 19 个计算工具。已安装的旧版本不会自动更新，历史 preview.7 仍是普通 24 项、游客 18 项；以宿主实际发现的工具为准。

**普通排盘（含行运、返照及推进）和游客六爻不需要购买。** 本机 MCP 的本命分析、单档分析、事件分析、星象检索（以及传统 Native 的分析能力查询和预设读取）均须有效全功能权益（与不限档案保存数量资格一致），网站智能体或分析限时免费不等于本机专业分析权限；全功能权益已包含单档分析，无需另购。当前一月全功能 $7／¥31，含四大分析、档案额度扩展及智能体使用权限，不含模型调用额度，以[官网功能及定价介绍](https://www.deepdivination.com/features/#pricing)为准。仅在实际返回 `payment_required` 或 `profile_limit_reached` 时，才使用回执给出的官方定价链接；登录、授权、核验或同步失败并非购买要求。免费账号可保存十份不同身份的档案，临时排盘不受此限制。

[preview.12 历史发行](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.12) 保持不变。

### 注册模块（preview.14 已引入）

官方连接器实际声明 `query_registered_modules` 且用户独立同意 `modules:read` 后，先使用 `operation: list` 获取全部可见模块的精简目录（ID、名称、简介、版号，不含正文），由智能体根据用户任务自行选择；再用 `operation: get`、准确 `module_id` 及目录所得 `version` 阅读选定方法。版本不符时重新列目录再选，不猜 ID、不逐篇获取全部正文；没有合适模块则不用。

模块可提供小说大纲、命盘研究、沟通准备等方法；它不是新工具，不证明事实，也不产生权限、付费权益或人类确认。比如阅读通话准备模块不能直接拨号，仍必须有独立获准的实际通话工具及必要的用户确认。不要把私有方法转交其他服务。旧授权不会自动扩展，缺少模块权限不是付费错误，也不应重新发起设备验证码授权。传统本机直连与游客不提供此模块读取入口，云模式本机运行包也不重复声明账号工具。新模块发布后可直接查询，无需重新安装。

需账号连接器独立支持该能力；正式服务对应版本验收前，只在明确已授权的测试站使用，以实际发现的工具及用户授权为准。

### preview.13（历史发行不变）：批量星象检索

- 一次检索全部活动档案、A–E 分组、明确授权的档案 ID，或用户自己提供的临时出生资料。临时档案不保存、不占档案额度；默认排除档案包副本，明确授权的快照 ID 仍可选。
- 根据实际发现的 `run_astro_search` 参数，使用 `version:"uap/1"`、`operation:"execute"`、`batch:{source:{kind:"group",group:"B"},range:{kind:"age",from:25,to:65},axes:["age"]}`、`conditions:[{ref:"jupiter",tech:"vedic",mode:"vedic_annual_tp",point:"Jupiter",groupBy:"House"}]` 及 `logic:"AND"`。不逐人读取、不逐年排盘、也不逐宫重跑。支持自然年、真实年龄、分组与分类联合统计，继续复用既有专业计算与交并集逻辑，完整规则见 Skill。
- 一次任务授权与执行；若返回处理中，使用同一结果引用和原授权请求查询 `operation:"status"`，也可取消；延续数值优先分页。应报告各类真实分母、实际观察数和缺失覆盖，未知不能当作零。
- 本地合成验收：66 人、25–65 岁，41×12 共 492 格的数值、去重人数及每龄分母与独立逐盘对照一致。2,706 个人龄区间共有 2,702 张实际返照盘（601 人龄零张、597 人龄两张），不是漏算。非正式站性能承诺。
- 云端批量授权需要兼容的测试站服务。网站页面、权限范围及会员权益未更改，保留原单档星象检索。

### preview.12（历史发行）

- 四大分析原工具支持统计分组与多维联合结果。例如本命分析可在同一次调用中使用印占月亮宫位（`groupBy:"House"`）与八字关系（`groupBy:"Interaction"`），不指定某一宫位筛选。各分析使用实际声明的参数，区分命盘人数、事件数、去重实体、评分及时间区间。
- 大型成功结果可返回 `statisticsDelivery:"counts-first-v1"`、数值统计和原 `resultRef`。仅需人数、数值、分布、矩阵或数值CSV时，优先使用首包已有统计，足够就不分页。缺数值且实际 schema 支持 `view:"statistics"` 时，必须优先走该视图；同一分析工具使用 `operation:"page"`、同一 `resultRef`、原 readPath 作为 path，schema 允许时取 `limit=256`，按 nextOffset 续页；仅在需要时使用实际 `slice:[{axis:2,key:"实际维度键"}]`。不要读取 `profileIds`、成员名单或原始证据来求数值；只有用户明确要求某格成员或见证时才读该格原始详情。只有确认实际 schema 未声明数值分页时才使用兼容原始页，不因超时或错误回退，不重新计算。云模式仍用同一已授权 request_id。部分覆盖或溢出时缺失格不是零，重叠分类不能相加当作去重人数，完整结果 4 MiB 上限不变。本次仅更新仓库使用说明，已发布 preview.12 运行包和安装器不变，已有安装不会自动更新。
- `query_user_profiles` 的大档案时间线可返回 `timeline_page`。使用同一 `operation:"get"`、精确 `profile_id` 和 `next_cursor`（填作 `timeline_cursor`）继续，直到 `complete:true`。续页持续验证原账号、档案和披露权限；授权或档案版本变更使游标失效。事件正文仍独立受 `events:read` 控制。账号端新增行为需要对应测试服务；旧版 Native 在需要分页时会明确提示升级，不会把不完整时间线冒充完整结果。
- 无新增工具名、账号授权范围或权益变更；官网账号连接器依旧只提供授权及账号数据，不代算。

**preview.12 本地验收：** 公开运行包通过版权、秘密及清单审计、离线安装自检和 19 个游客工具。使用同版源码构建的独立真实 SDK 合成联动在两种站点地址和云/传统模式下对 282 个合成档案的三维统计切片逐格核对原始成员，撤销及重启后拒绝旧授权。实际 Mac 安装器 12 项隔离测试通过，覆盖全新/重复安装、回滚、保留已有设置和历史包升级。这是本地与合成环境验收，不宣称正式站已部署新功能、不保证跨虚拟机持久化，也未访问实际用户档案。

### preview.11 历史新增（原发行不变）

- 云优先账号模式、独立本地分析准备工具、24 项本地目录；云模式不访问本机账号凭据库，也不重复提供云档案查询工具。原传统目录和强制离线游客保留。
- 独立官网账号连接器最多九项业务工具，实时检查授权范围、同步、权益与独立写入审核。

### 延续 preview.10 稳定性修复

- 仅受限联动的官网单次证明请求等待上限从20秒延长至45秒，原有账号登录和令牌接口不变。官网连接器优化独立授权查询的并行读取，不减少实时权限、付费、撤销、档案版本和最终校验。
- 云端账号联动**不需要再独立授权本机账号**，即使本机账号状态显示未连接或等待授权。参数错误、网络回执超时与实际授权拒绝是不同情况，不应为此重复发起设备授权或重放一次性证明。
- preview.11 实际安装包通过两种环境、云/传统模式共24次合成专业分析、签名验真、21秒回执延迟、4次大结果分页、撤销与重启拒绝测试，未使用本机账号凭据；不保证所有第三方平台或跨虚拟机行为。

### 延续 preview.9 功能

- 默认活动档案查询不混入档案包历史副本或回收站原件；明确指定历史来源及已授权的包成员 ID 才读取对应历史副本。同名的真实独立档案不合并。
- 新增受限本地分析授权桥：远程账号连接器核实真实账号权限与全功能权益，原四大分析在本地完成。preview.9/.10 的联动仅面向获准测试；preview.11 在正式站实际入口验收后面向兼容客户端提供此联动。云模式使用独立 `prepare_local_analysis`，传统模式保留 `connect_account` 同名操作；实际执行仍用原工具 `local_authorization`。不转交 OAuth 凭据，不能把 `allowed` 提示当作真实执行授权，也不自动跨站、切换账号。
- 云电脑与 Linux 常驻服务补充安全网络排查文档：实际 MCP 服务自己的出口代理、DNS/TLS、官方授权 metadata 和匿名 session 检查；不自动修改代理或反复要求授权。

### preview.8 延续的功能

- `query_user_profiles`：分页 `list`、按完整姓名 `find`、按明确档案 ID `get`。单档返回实际授权的已存字段、事件日期/年龄/标签；正文需单独 `events:read` 授权，MBTI 与荣格功能需既有网站本命披露权限；不返回私人备注或性别自述。传统 Native 排盘可直接使用已授权档案 ID；云模式只接受临时出生资料。
- `create_user_profile`：按明确请求及现有权限建档，核对真实出生资料和时区；只有 `status:saved` 才确认已保存。超过实际免费额度才提示相应权益。
- `update_user_profile`、`delete_user_profile`、`archive_user_profile`：三个写权限独立授权，旧授权不自动扩大；编辑只改指定字段，删除仅移入 30 天可恢复回收站，归档为复制独立快照而非移动原档或覆盖已有快照。已有档案包仅全档案范围且有归档权限时可查询和选择；每次实际写入均须本人打开官网核对链接确认，再按原 `request_id` 查看结果。
- `query_analysis_presets`：独立授权后读取授权档案范围内的同步预设，传统 Native 实际调用仍需有效全功能权益；独立官网连接器按实际网站预设权益判断。不会自动编辑或执行预设。
- `get_analysis_capabilities`：按实际授权查询现有分析能力和参数；不读取档案，也不执行分析。
- `query_registered_knowledge`：具备网站智能体使用权益并独立授权后，仅只读十二星座的原创象征解读节选（中、英），不是完整网站知识库；不读取或编辑私人知识。
- `cast_liuyao`：无需账号或人物资料，支持设备随机铜钱及用户明确提供数字起卦；返回机械卦象和真实 UTC 起卦时刻，不自动保存。

### 保留 preview.7 的扩展

- `run_event_analysis`（事件分析）：西占 17 种、印占 18 种推演模式（共 35 种，新增 28 种），涵盖太阳弧、行星返照、自定义返照及次限/三限/小限正逆推进等。按已保存的真实事件日期计算，不是连续时间扫描；时间不明或周期有歧义时，不当作反例。
- `run_event_analysis` 和 `run_astro_search`（星象检索）：支持十颗紫微流曜在大限、流年、流月的落宫条件；用 `ziweiCompound` 将宫位/星曜、交会、流曜中任意两类或三类，在同一已观察时段以 AND 组合。暂不支持流日落宫。
- `run_natal_analysis`（本命分析）及 `run_single_profile_analysis`（单档分析）：支持 `ziweiCompound`，同一本命盘同时满足宫位/星曜与交会关系，只记一次计数或条件分。

已有专业工具继续可用：

- `run_astro_search`（星象检索）：增加西占和印占的太阳弧、次限/三限/微限正逆推进、水金火木土返照及自定义返照（包括已有西占微限在内，各13种；保留既有年、月及行运模式）。使用同一工具 prepare、execute、page，支持实际回归结果和时间证据。精确的自定义时点需含时区；印占自定义 Tithi 另指定周期与方向。

- `get_human_design_chart`：本命人类图，支持临时出生资料或已授权档案；`get_human_design_transit_chart`：无档案也能查当前或明确时刻的过境天象，可选择本命叠加，不改变本命类型/权威。
- `get_vedic_return_progression_chart`：Tithi / Rao Tajika 年盘、月返、自定义 Tithi、五行星返照、太阳弧及次限/三限/微限正逆推，原本命、行运、年盘、大运工具保留。
- `get_western_return_progression_chart`：原返照及推进工具支持新增 `custom_return` 明确时刻返照与推进月相周期证据。
- `get_bazi_profile_datapoints`：可选 `at` 输出流年、流月、流日与当值大运；不传仍是本命。
- `get_time_chart`：Native 只开放 `tech: "qimen"`；指定经度和明确时区、时刻或当前时刻，无需出生资料。

**版本验证：** preview.11 实际安装包通过离线安装自检、三模式目录及初始化说明（传统27、云24、游客19）、合成签名联动与分页、撤销/重启拒绝、21秒回执延迟；真实隔离 Mac 安装器保留用户明确选择的 cloud/native 模式且拒绝未知模式。官网账号能力以正式站实际入口和真实授权为准，不保证所有第三方宿主或跨虚拟机持久性。历史版本的原验证记录与附件不变。该历史版四个发行附件包含安装器、运行包和各自 SHA256 校验文件；运行包内含第三方许可与软件物料清单。

- 运行包 SHA256：`6e46648d084daf30377360455ac70e9f280bc08aeac1f5ccb0f22a740a253e38`
- 安装器 SHA256：`b2d8c86b116788ca339a2f925db89530bb4839a1a28657c6f9d286323b66e9f1`
- 本版本 Skill SHA256：`f18be230a9ceec0994c87cc7d15034a397417e2844f2268ae1fb57f926e43747`

如对应版本发行附件尚不可取得，请勿安装，不要使用旧版校验值替代。

## 独立手动安装

其他支持 stdio 的客户端先满足上述两个运行环境要求，下载所选官方版本的同版 .tgz 与 `SHA256SUMS`。一次性游客任务使用私有任务目录、临时 HOME/缓存，并确保已验证 Node 在 PATH 中；不全局安装或注册：

```sh
shasum -a 256 -c SHA256SUMS
npm install --prefix ./runtime --ignore-scripts --no-audit --no-fund --registry=https://registry.npmjs.org ./deepdivination-native-mcp-0.1.0-preview.15.tgz
DD_NATIVE_GUEST=1 ./runtime/node_modules/.bin/deepdivination verify
```

随后按 [Skill 的真实游客 MCP 握手和排盘检验](skills/deepdivination/SKILL.md#task-scoped-guest-recipe-for-maclinux-or-an-approved-cloud-computer)执行。仅在用户明确要求长期安装且宿主允许时，采用：

```sh
shasum -a 256 -c SHA256SUMS
npm install -g --ignore-scripts --registry=https://registry.npmjs.org ./deepdivination-native-mcp-0.1.0-preview.15.tgz
deepdivination verify
```

Linux 可使用 `sha256sum -c SHA256SUMS`。首次安装从官方 npm 单独获取固定依赖 `astronomy-engine@2.1.19`（不随包重分发）；已有获准使用的官方依赖原始包时可对两个归档执行离线 npm 安装。对于单独安装的运行包，在桌面客户端配置可执行文件的绝对路径与唯一参数 `mcp`。只在未通过安装器注册过时，Codex 可用：

```sh
codex mcp add deepdivination -- "$(command -v deepdivination)" mcp
codex mcp get deepdivination
```

传统 Linux 账号模式仍可使用原有 `deepdivination login` 流程；云模式使用独立官网连接器而非本机登录。Windows 按支持的运行环境使用游客功能。不要把受限沙箱中的临时命令当作已注册的桌面进程。

## AI Skill 与范围

[SKILL.md](skills/deepdivination/SKILL.md) 包含工具名称、参数示例及账号恢复与授权规则。Skill 本身不执行排盘，以宿主实际发现的工具及参数为准。

游客排盘在执行程序的电脑（用户本机或获准使用的 AI 云电脑）完成，不由 DeepDivination 网站代算；账号授权、云档案、权益确认与档案管理需联网，云端 AI 可能处理聊天输入与工具结果。须提供 IANA 时区或明确 UTC 偏移。不附带未获再分发许可的恒星/Paran 资料、现代易经释义及奇门格局表；奇门机械排盘仍可用，依赖缺失资料的分析不会执行。结果用于象征性研究和自我观察，不是科学预测或高风险决策依据。
