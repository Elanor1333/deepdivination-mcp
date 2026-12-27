<p align="center">
  <a href="https://www.deepdivination.com/"><img src="https://www.deepdivination.com/favicon.svg" width="64" height="64" alt="DeepDivination"></a>
</p>

<h1 align="center">DeepDivination Local MCP &amp; Skill</h1>

<p align="center">
  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a> · <a href="skills/deepdivination/SKILL.md">SKILL.md</a>
</p>

DeepDivination provides professional Chinese, Indian and Western astrology research tools. This repository is dedicated to its local stdio MCP and AI Skill.

**[Get preview.7](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.7)** · Local calculation, optional account connection, one installation on supported Mac Codex hosts.

Previous releases: [preview.6](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.6) · [preview.5](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.5) · [preview.4](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.4). Their downloads and checksums remain unchanged.

## Use the repository link directly

Give your AI this repository URL, ask it to read [the Skill](skills/deepdivination/SKILL.md), and state your chart request. For guest charts, the AI should finish the calculation in the current conversation: use the already available professional tools first; if those are absent, run the verified official stdio MCP in a permitted task-local directory on your computer; if that cannot run, use an authorized executable AI cloud computer instead. Each path calls the same real professional MCP tools.

**A permanent installation, global registration, account login and a new chat are not prerequisites for guest calculations.** The AI should handle the temporary runtime and tool calls itself within its permissions. Only ask you to intervene when it genuinely cannot continue.

**An ordinary mobile chat with no runnable local MCP host?** Open the [DeepDivination mobile website](https://www.deepdivination.com/) directly. A missing runtime is not a paid-entitlement error; do not repeat installation, authorization or purchase to work around it.

## What would you like to explore?

Copy the [repository URL](https://github.com/Elanor1333/deepdivination-mcp) into your AI, ask it to follow [SKILL.md](skills/deepdivination/SKILL.md), then try one of these prompts.

### 🎬 What do the stars of pop music have in common?

> Compare the natal charts of Taylor Swift, Beyoncé and Lady Gaga across Ba Zi, Western and Vedic astrology. What career and creative configurations recur, and what makes each chart distinct? Use only authorized profiles or verified birth inputs and flag uncertain birth times.

### ⚔️ Allies and rivals in history

> Compare the charts and relationship chart of Winston Churchill and Franklin D. Roosevelt. Relate their chart patterns to documented moments of cooperation and disagreement, without guessing their private motives.

### 🏆 The anatomy of achievement

> Using my authorized entrepreneur profiles, find recurring planetary placements, houses and aspects across their charts. Compare the frequencies with an appropriate control group and show the sample sizes and data coverage.

### 🎭 A career told through its turning points

> Pick an actor from my authorized archive. Compare their documented debut, breakthrough and award dates with the relevant transits, progressions and dashas. Show the actual chart data and distinguish observations from interpretations.

### 🌍 What if I moved to another city?

> Compare Tokyo, New York and London using my birth chart, astrocartography and relocation charts. Show the nearest planetary lines and explain the different symbolic themes for each location.

### 🔭 A celestial treasure hunt

> Using my authorized chart, search the next two years for Jupiter–Saturn trines. Return the exact dates and the matching configurations. If a search exceeds the tool's supported range, explain how to narrow it.

### 🧬 The same birthday, different charts

> Calculate charts for two fictional women born on 2000-01-01 in Shanghai, one at 08:00 and the other at 20:00. Compare what changes in Ba Zi, Western astrology, Vedic astrology and Zi Wei Dou Shu.

You can begin with temporary birth inputs as a guest. Research across synced profiles, event histories and analysis tools requires account authorization and the relevant account entitlements. The examples are exploratory research questions; they do not promise celebrity data, verified birth times, causal findings or predictions of real-world success.

## Optional permanent installation on Mac

Ask your locally executing Codex AI:

> Install DeepDivination local MCP preview.7 from its official GitHub release. Download the macOS installer and its checksum file, verify them, and ask for my approval before running the installer. Install the local engine, Skill and plugin together.

Alternatively, download `install-deepdivination-macos.command` and `INSTALLER-SHA256SUMS` from the [release](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.7), then run this once in their download directory as your normal user:

```sh
shasum -a 256 -c INSTALLER-SHA256SUMS && /bin/sh ./install-deepdivination-macos.command
```

The installer obtains the integrity-pinned runtime and dependency from official sources, installs the Skill and registers the local desktop plugin, without requiring separate npm installation or MCP registration. It does not authorize an account. Do not run with sudo. The shell installer is not a signed/notarized macOS package; checksums verify integrity, not publisher identity.

For future sessions, reload the host's tools if necessary. If the current conversation cannot reload them, the AI should still finish the current guest calculation using the task-local path in the Skill. Do not register another server or copy a second Skill. Temporary birth data does not require account connection.

Verified on Apple Silicon Mac with Codex CLI 0.175 and the ChatGPT desktop local engine 0.179. Intel runtime archives verified; Intel hardware and the full ChatGPT desktop plugin UI are not yet independently tested. A plain chat without a runnable computer cannot launch stdio MCP. If the AI has an authorized cloud execution environment, the Skill instructs it to use the same released MCP for guest calculation when the local route is unavailable. No Mac account credentials are transferred. This is not an official directory listing or a remote MCP URL.

## Connect or recover your account

Ask your AI: **“Connect my DeepDivination account and give me the authorization link.”** The MCP running on your Mac or an authorized private Linux host returns an expiring official homepage link and comparison code. Open it on your phone or another trusted browser, match the code shown in the conversation, sign in or register, choose the allowed profiles and optional creation, then confirm. Return to the original MCP to verify its account status. The phone will not redirect to localhost and need not share the computer's network.

If a connection stops working, ask the same registered host to check its status. If the old authorization was rejected, explicitly ask it to reconnect. A verified account does not need a new link, and a temporary verification failure does not mean you signed out. Never share your callback URL or credentials. The [connection management page](https://www.deepdivination.com/native/oauth/connections) shows existing grants for the current website account; it is not a link that connects a new local process.

macOS Keychain and Linux Secret Service securely persist connections. An isolated Linux cloud host without a system vault may explicitly use `DD_NATIVE_CREDENTIAL_MODE=session`; authorization lasts only in that process, and a restart needs new consent. Earlier preview.4/.5 keep their original same-device callback flow. Never give an AI login codes, callback URLs or credentials.

**Ongoing consent (preview.7).** After you explicitly choose ongoing consent on the website, the MCP authorization remains valid until revoked; ordinary website logout or browser-session expiry does not revoke it. Account eligibility, scoped profile permissions and current tool entitlements are still checked. The actual `authorization_duration: "until_revoked"` status confirms the new policy; old grants are not silently upgraded. View or revoke it in Personal account → MCP authorization management, without leaving the account dialog.

For cloud computers or cloud browsers, keep the same registered MCP and its private secure vault and durable state. Check the actual `status`, `credential_storage` and `credential_persistence` before starting a new authorization. Mac Keychain or Linux Secret Service persistence requires the same OS account and vault; container recreation requires the same private durable state and lock namespace. Explicit session-only mode needs new consent after process restart. Never store credentials in chat, plain files, environment variables or package settings.

## Available tools

Preview.7 provides **18 offline professional chart tools** across Indian astrology, Western astrology, Ba Zi, Zi Wei, Qi Men and Human Design. Normal discovery is stable at **24 tools** (18 chart tools + five account-only business tools + `connect_account`), including before authorization. This does not confer account access: creation and the four analyses (`run_natal_analysis`, `run_single_profile_analysis`, `run_event_analysis`, `run_astro_search`) each check live scope and entitlements. Forced offline `DD_NATIVE_GUEST=1` exposes only the 18 chart tools. A verified `payment_required` or `profile_limit_reached` can return the correct site Features and Pricing link; temporary connection or verification failure is not a purchase requirement.

New in preview.7:

- `run_event_analysis`: 17 Western and 18 Vedic predictive modes (35 in total, 28 added), including solar arc, planetary returns, custom returns and direct/converse secondary, tertiary and minor progressions. Evaluate actual saved event dates, not a range scan. Unknown dates or ambiguous periods are unavailable, not negative results.
- `run_event_analysis` and `run_astro_search`: Ziwei moving auxiliary-star placements for ten stars, across decade/year/month layers; `ziweiCompound` combines two or three independent palace, convergence and moving-star conditions with AND in the same observed period. No day-layer moving-star placement.
- `run_natal_analysis` and `run_single_profile_analysis`: `ziweiCompound` combines natal palace/star conditions and convergence on the same chart, producing one count or condition score.

Existing professional tools also include:

- `run_astro_search`: predictive Western and Vedic search modes for solar arc, direct and converse secondary/tertiary/minor progressions, Mercury–Saturn returns and custom returns (13 modes per system including the existing Western minor progression). Existing annual, monthly and transit modes remain. Use prepare, execute and page in the same tool; custom instants require an explicit zone, and Vedic custom Tithi also needs a cycle unit and direction.

- `get_human_design_chart`: natal Human Design, using temporary birth details or one authorized profile; `get_human_design_transit_chart`: current or explicitly zoned instant without a birth, optionally overlaid on natal data. Transit does not alter natal type or authority.
- `get_vedic_return_progression_chart`: Tithi/Rao Tajika annual returns, Tithi monthly/custom returns, five planetary returns, solar arc and direct/converse progressions. The original natal, transit, annual and Dasa tools remain.
- `get_western_return_progression_chart`: new `custom_return`, explicit zoned instant, and lunar-cycle evidence for supported progressions. Existing return modes remain.
- `get_bazi_profile_datapoints`: optional `at` adds annual, monthly and daily flow pillars and active DaYun; omitted `at` retains natal output.
- `get_time_chart`: the native schema exposes `tech: "qimen"` only; supply longitude, IANA/UTC zone and the requested instant (or current time), without a birth record.

**Release validation:** The phone authorization and durable private Linux credential-vault restart path were exercised in a test environment. The current package has independently checksummed assets, third-party notices and an SBOM. Check both release checksum files before installation. See the release notes for the precise package test results.

## Manual standalone installation

For other documented stdio-compatible hosts, download the matching .tgz and `SHA256SUMS` from the release. A supported Node.js version with full ICU and matching timezone data must pass self-verification:

```sh
shasum -a 256 -c SHA256SUMS
npm install -g --ignore-scripts --registry=https://registry.npmjs.org ./deepdivination-native-mcp-0.1.0-preview.7.tgz
deepdivination verify
```

On Linux, use `sha256sum -c SHA256SUMS`. The first install fetches the exact separate `astronomy-engine@2.1.19` dependency from official npm; it is not bundled. To install offline, supply an authorized original upstream tarball and install both archives with `npm install -g --offline --ignore-scripts`. A separately installed runtime must be registered with the desktop client's absolute executable path and the single argument `mcp`. For Codex, only if not already registered by the installer:

```sh
codex mcp add deepdivination -- "$(command -v deepdivination)" mcp
codex mcp get deepdivination
```

Linux uses the original `deepdivination login` flow, Windows is guest-only. Do not confuse a temporary, restricted shell with the registered desktop process.

## AI Skill and scope

[SKILL.md](skills/deepdivination/SKILL.md) contains tools, parameter examples, account recovery and consent rules. The Skill alone does not install or calculate anything. The actual tool catalog and schema are authoritative.

Guest calculations run in the executing computer (the user’s device or an authorized AI cloud computer), not on DeepDivination’s website. Account authorization, cloud profile reads, entitlement checks and creation require network access; cloud AI may process conversation inputs and tool results. Supply an explicit IANA timezone or supported UTC offset. Restricted fixed-star/Paran references, modern I Ching commentary and Qi Men pattern data without redistribution clearance are excluded. Mechanical Qi Men charts remain available; analyses requiring omitted data are unsupported. Missing data is not zero matches. Interpretations are symbolic research and self-observation, not established scientific predictions or a basis for high-stakes decisions.
