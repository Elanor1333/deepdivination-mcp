<p align="center">
  <a href="https://www.deepdivination.com/"><img src="https://www.deepdivination.com/favicon.svg" width="64" height="64" alt="DeepDivination"></a>
</p>

<h1 align="center">DeepDivination Local MCP &amp; Skill</h1>

<p align="center">
  <a href="README.md">English</a> · <strong>简体中文</strong> · <a href="skills/deepdivination/SKILL.md">SKILL.md</a>
</p>

DeepDivination 是中占、印占与西占的术数研究工具。本仓库只提供可在用户电脑或 AI 自己获准使用的云电脑上运行的 stdio MCP 和 AI Skill。

**[获取 preview.7](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.7)** · 本机计算、可选账号连接、Mac 桌面宿主一次安装。

历史发行：[preview.6](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.6) · [preview.5](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.5) · [preview.4](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.4)。原下载文件和校验值保持不变。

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

> 帮我从 DeepDivination 官方 GitHub 发行页安装 preview.7 本机 MCP。下载 macOS 安装器和校验文件，确认校验通过后向我请求批准，一次安装计算引擎、Skill 和插件注册。

也可以从[发行页](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.7)下载 `install-deepdivination-macos.command` 和 `INSTALLER-SHA256SUMS`，在存放这两个文件的目录以普通用户运行一次：

```sh
shasum -a 256 -c INSTALLER-SHA256SUMS && /bin/sh ./install-deepdivination-macos.command
```

安装器从官方来源获取并校验固定版本的运行环境和依赖，一次准备专业计算引擎、Skill 和桌面插件注册，不需要自己安装 npm、复制 Skill 或添加 MCP。安装不会自动连接账号。不使用 sudo。这是 shell 安装器，不是经过 Apple 签名和公证的 macOS 安装包；校验码用于检查内容完整性，不是发布者数字签名。

长期安装后，后续会话可按需要重新加载宿主工具。如果当前会话无法重新加载，AI 仍应按 Skill 的任务级临时运行方式完成当前游客排盘。不要重复注册另一个同名 MCP 或复制另一份 Skill。仅手填出生资料的排盘无需连接账号。

已在 Apple Silicon Mac 的 Codex CLI 0.175 与 ChatGPT 桌面内置本地引擎 0.179 验证。Intel 运行环境的官方归档已校验，但未在 Intel 真机测试，ChatGPT 桌面插件完整 UI 也尚未独立验收。无法执行程序的纯聊天环境不能运行 stdio MCP；但如果 AI 自己具备获准使用的云电脑，本机不可用时可以在云电脑运行同一 MCP 程序并以游客方式计算，不会转移 Mac 账号凭据。本发布不是正式插件商店上架，也不是远程 MCP 地址。

## 连接或恢复账号

对 AI 说：**「连接我的 DeepDivination 账号，把授权链接给我。」** 尚未连接时，让安装在 Mac 或获准使用的独立 Linux 云电脑上的 MCP 返回限时官网链接和核对码。手机或另一台可信设备打开官网链接，核对与对话一致的代码，登录或注册、选择允许读取的档案及是否允许建档，再亲自确认授权。回到原 MCP 查询连接状态；手机不跳回 localhost，也不需要电脑和手机处于同一网络。

如果连接中断，请同一个已注册的本机 MCP 检查实际连接状态。旧授权被明确拒绝时，可以主动让 AI 重新授权并发链接；已有效连接无需新链接，临时无法核验不等于已退出账号。不要分享回调地址或凭据。[连接管理页面](https://www.deepdivination.com/native/oauth/connections)用于查看当前网站账号的已有授权，不能替代新授权链接。

macOS 钥匙串或 Linux Secret Service 可以安全持久化凭据；个人隔离 Linux 云电脑若无安全系统凭据库，可明确配置 `DD_NATIVE_CREDENTIAL_MODE=session`，仅在该 MCP 进程内存中保存，退出后须重新授权。旧 preview.4/.5 仍走同机回调，以它们实际发现的功能为准。不得把登录验证码、回调或令牌交给 Agent。

**持续授权（preview.7）。** 用户在官网亲自确认持续授权后，有效期至主动撤销；普通网站退出及浏览器登录会话到期不再自动撤销。账号状态、同步、档案范围、新建权限与功能权益仍会检查。工具实际返回 `authorization_duration: "until_revoked"` 才确认持续授权，旧授权不会自动升级。可以在官网「个人账号 → MCP 授权管理」弹窗内查看和撤销。

云电脑、云浏览器应保留同一个已注册的 MCP、可访问的安全私有凭据库和持久状态，先通过 `status` 核实 `credential_storage`、`credential_persistence`，不要反复新授权。Mac 钥匙串或 Linux Secret Service 要求同一安全账号及凭据库；容器重建还需原私有持久状态及锁空间。无安全凭据库而显式使用会话模式时，进程重启确实需要重新授权。不要将凭据写入普通文件、环境变量、聊天或安装配置。

## 可以使用的工具

Preview.7 离线可计算 **18 个专业工具**，覆盖印占、西占、八字、紫微、奇门和人类图。普通模式固定发现 **24 个工具**（18 个排盘、5 个账号业务、1 个 `connect_account`），未连接也可看到目录，但不代表已授权。建档和四大分析 `run_natal_analysis`、`run_single_profile_analysis`、`run_event_analysis`、`run_astro_search` 在调用时检查真实范围及权益。显式 `DD_NATIVE_GUEST=1` 的完全离线模式只提供 18 个计算工具。仅确认 `payment_required` 或 `profile_limit_reached` 才可能返回对应网站功能与定价入口；授权、连接或核验故障不代表需要购买。

preview.7 新增及扩展：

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

**版本验证：** 手机授权、独立 Linux 私有凭据库的重启持久性已在测试环境验证。本版公开包含独立校验值、第三方许可与软件物料清单。安装前核对同版本的两个发行校验文件，实际包测试结果以发行说明为准。

## 独立手动安装

如果使用其它支持本机 stdio 的客户端，从发行页取得对应版本 .tgz 和 `SHA256SUMS`。需要支持的 Node.js 版本、完整 ICU 和匹配的时区数据，并通过自检：

```sh
shasum -a 256 -c SHA256SUMS
npm install -g --ignore-scripts --registry=https://registry.npmjs.org ./deepdivination-native-mcp-0.1.0-preview.7.tgz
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

游客排盘在执行程序的电脑（用户本机或获准使用的 AI 云电脑）完成，不由 DeepDivination 网站代算；账号授权、云档案、权益确认与建档需联网，云端 AI 可能处理聊天输入与工具结果。须提供 IANA 时区或明确 UTC 偏移。不附带未获再分发许可的恒星/Paran 资料、现代易经释义及奇门格局表；奇门机械排盘仍可用，依赖缺失资料的分析不会执行。结果用于象征性研究和自我观察，不是科学预测或高风险决策依据。
