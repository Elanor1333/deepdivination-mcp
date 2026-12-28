<p align="center">
  <a href="https://www.deepdivination.com/"><img src="https://www.deepdivination.com/favicon.svg" width="64" height="64" alt="DeepDivination"></a>
</p>

<h1 align="center">DeepDivination Local MCP &amp; Skill</h1>

<p align="center">
  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a> · <a href="skills/deepdivination/SKILL.md">SKILL.md</a>
</p>

DeepDivination provides professional Chinese, Indian and Western astrology research tools. This repository is dedicated to its local stdio MCP and AI Skill.

**[Get preview.10 (pre-release)](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.10)** · Local calculation, optional account connection, one installation on supported Mac Codex hosts.

**Pre-release boundary:** the new remote-account bridge for local professional analyses is available only in the authorized test environment. The production account connector is not open. Existing production Native account connection and guest offline charts are unchanged. Users not testing this bridge may keep [preview.8](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.8).

Previous releases: [preview.9](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.9) · [preview.8](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.8) · [preview.7](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.7) · [preview.6](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.6) · [preview.5](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.5) · [preview.4](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.4). Their downloads and checksums remain unchanged.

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

> Install DeepDivination local MCP preview.10 pre-release from its official GitHub release. Download the macOS installer and its checksum file, verify them, and ask for my approval before running the installer. Install the local engine, Skill and plugin together.

Alternatively, download `install-deepdivination-macos.command` and `INSTALLER-SHA256SUMS` from the [pre-release](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.10), then run this once in their download directory as your normal user:

```sh
shasum -a 256 -c INSTALLER-SHA256SUMS && /bin/sh ./install-deepdivination-macos.command
```

The installer obtains the integrity-pinned runtime and dependency from official sources, installs the Skill and registers the local desktop plugin, without requiring separate npm installation or MCP registration. It does not authorize an account. Do not run with sudo. The shell installer is not a signed/notarized macOS package; checksums verify integrity, not publisher identity.

For future sessions, reload the host's tools if necessary. If the current conversation cannot reload them, the AI should still finish the current guest calculation using the task-local path in the Skill. Do not register another server or copy a second Skill. Temporary birth data does not require account connection.

Verified on Apple Silicon Mac with Codex CLI 0.175.0 and the ChatGPT desktop local engine 0.180.0-alpha.5.1. Intel runtime archives verified; Intel hardware and the full ChatGPT desktop plugin UI are not yet independently tested. A plain chat without a runnable computer cannot launch stdio MCP. If the AI has an authorized cloud execution environment, the Skill instructs it to use the same released MCP for guest calculation when the local route is unavailable. No Mac account credentials are transferred. This is not an official directory listing or a remote MCP URL.

## Connect or recover your account

Ask your AI: **“Connect my DeepDivination account and give me the authorization link.”** The MCP running on your Mac or an authorized private Linux host returns an expiring official homepage link and comparison code. Open it on your phone or another trusted browser, match the code shown in the conversation, sign in or register, choose the allowed profiles and optional creation, then confirm. Return to the original MCP to verify its account status. The phone will not redirect to localhost and need not share the computer's network.

If a connection stops working, ask the same registered host to check its status. If the old authorization was rejected, explicitly ask it to reconnect. A verified account does not need a new link, and a temporary verification failure does not mean you signed out. Never share your callback URL or credentials. The [connection management page](https://www.deepdivination.com/native/oauth/connections) shows existing grants for the current website account; it is not a link that connects a new local process.

macOS Keychain and Linux Secret Service securely persist connections. An isolated Linux cloud host without a system vault may explicitly use `DD_NATIVE_CREDENTIAL_MODE=session`; authorization lasts only in that process, and a restart needs new consent. Earlier preview.4/.5 keep their original same-device callback flow. Never give an AI login codes, callback URLs or credentials.

**Ongoing consent (since preview.7).** After you explicitly choose ongoing consent on the website, the MCP authorization remains valid until revoked; ordinary website logout or browser-session expiry does not revoke it. Account eligibility, scoped profile permissions and current tool entitlements are still checked. The actual `authorization_duration: "until_revoked"` status confirms the new policy; old grants are not silently upgraded. View or revoke it in Personal account → MCP authorization management, without leaving the account dialog.

For cloud computers or cloud browsers, keep the same registered MCP and its private secure vault and durable state. Check the actual `status`, `credential_storage` and `credential_persistence` before starting a new authorization. Mac Keychain or Linux Secret Service persistence requires the same OS account and vault; container recreation requires the same private durable state and lock namespace. Explicit session-only mode needs new consent after process restart. Never store credentials in chat, plain files, environment variables or package settings.

## Available tools

Preview.10 preserves **19 guest professional calculation tools** covering Vedic and Western astrology, Ba Zi, Zi Wei, Qi Men, Human Design and Liuyao. Normal discovery initially lists **27 tools** (19 guest calculations + seven account business tools + `connect_account`), up to **32** with verified separate permissions for three profile-management tools and two restricted libraries. Discovery does not grant access or a paid entitlement. Forced offline `DD_NATIVE_GUEST=1` exposes only the 19 guest tools. Existing installations do not update automatically; historical preview.7 remains 24 normally discovered and 18 forced-guest tools. Check the running host’s actual catalog.

**Ordinary charts, including transits, returns and progressions, and guest Liuyao do not require purchase.** Local MCP natal analysis, single-profile analysis, event analysis, Astro Search, analysis capabilities and saved-preset reads require an active All Access entitlement (the same eligibility as unlimited saved profiles). Temporary free website Agent or analysis access does not grant those local professional tools. All Access includes single-profile analysis; no second single-profile purchase is needed. The current one-month All Access plan is USD 7 / CNY 31, including the four analyses, expanded profile quota and Agent access, not model usage credits; see the [official Features and Pricing page](https://www.deepdivination.com/features/#pricing) for actual pricing. Only verified `payment_required` or `profile_limit_reached` results warrant the official pricing link returned by the tool. Login, consent, verification or sync failure is not a purchase requirement. Free accounts can save ten distinct profiles; temporary charts are not subject to this saved-profile quota.

### Fixed in preview.10 (pre-release)

- The test-only local-analysis bridge now waits up to 45 seconds for the exact official proof request instead of aborting at 20 seconds. The ordinary Native login and token APIs retain their existing time limits. The official connector also reduces redundant sequential authority reads without removing any live permission, membership, revocation or final-state checks.
- Preparing a delegated local analysis does **not** require separate Native account login, even if the local account status is not connected or awaiting approval. Invalid original analysis parameters, a timed-out response and rejected authorization are distinct outcomes. Do not start a separate device flow or replay a consumed proof to handle these errors.
- The installed package passed an isolated synthetic official-account end-to-end test with a genuine 21-second delayed second HTTP reply, actual signature/SQL authority checks and a real local natal calculation, without Native credentials. A retest in the actual third-party platform is still required.

### Preserved preview.9 features

- Active profile discovery no longer mixes independent archive snapshots or trashed originals. Explicit archive queries or an already authorized archive-member ID read the corresponding historical snapshot without deduplicating distinct people by name.
- A narrowly scoped remote-account proof can authorize one exact local professional-analysis job. Native `connect_account` `prepare_local_analysis` produces a public signed challenge; the separately authorized official account connector verifies the real account and entitlement through `authorize_local_analysis`. The original Native tool uses `local_authorization` and computes locally. The bridge is **test-only**, with explicitly approved test access and matching environment; the production account connector is not open. Existing ordinary Native production login and guest calculations retain their original behavior. Never transfer OAuth credentials or treat an `allowed` hint as authority.
- Cloud and Linux background-service troubleshooting now explains checking the registered process's authorized proxy, DNS/TLS and exact official metadata and anonymous session before requesting consent again, without changing security settings automatically.

### Preserved preview.8 features

- `query_user_profiles`: paginated `list`, exact-name `find` and exact-ID `get`. A single authorized profile returns saved fields and event dates/ages/tags. Event text requires separate `events:read` approval; MBTI and Jungian functions require the existing website natal-disclosure permission. Private notes and self-described gender are not returned. Chart tools can use an authorized profile ID directly.
- `create_user_profile`: create only on explicit request and with existing permissions; verify birth details and timezone. Only `status:saved` proves persistence; verified free-quota rejection is distinct from other failures.
- `update_user_profile`, `delete_user_profile`, `archive_user_profile`: independent write grants; existing authorizations do not silently expand. Update changes only the requested fields, deletion moves an active profile to the 30-day recoverable Trash, and archive copies an independent snapshot without moving the original or overwriting prior copies. Existing pack selection/listing needs all-profile scope and archive permission. Each proposed write requires the user’s own website review/approval, followed by checking its result using the original `request_id`.
- `query_analysis_presets`: separate consent permits reading synced presets within the authorized profile scope, with verified active All Access entitlement. No edit or analysis run is implied.
- `get_analysis_capabilities`: discover supported currently authorized analysis modes and parameters without reading profiles or computing results.
- `query_registered_knowledge`: separate official-knowledge consent and website Agent access permit read-only access to rights-cleared original excerpts about the twelve zodiac signs in Chinese and English. This is not the complete website library; private knowledge cannot be read or edited.
- `cast_liuyao`: guest coin casting with device randomness or explicit user-provided numbers. No account or birth data is required; it returns the mechanical hexagram and actual UTC casting time without saving automatically.

### Retained preview.7 extensions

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

**Pre-release validation:** preview.10 was checked by isolated runtime package installation, file-manifest and tool-catalog validation, and synthetic end-to-end local-analysis authorization over both official environment shapes. Real joint platform use, cross-VM behavior and production bridge rollout remain unverified. Previous release assets and validation records are unchanged. This pre-release has four attachments (runtime archive, installer and their two checksum files); third-party notices and an SBOM are included in the runtime archive.

- Runtime archive SHA256: `7af1b19e764db65399239cdac6f895ccbf785c9ae753eb69e3c1d5b0557f27b7`
- Installer SHA256: `ca64357477a137ad2745e5f50c98da174715499b36b5cd28d0312d12c30d56cb`
- Skill SHA256 for this version: `8aad7151ff3e5666f31173cd36200a6faeea167be94e8e30181ab5528459b361`

If the matching versioned release assets are not yet available, do not install; never substitute a previous version’s checksums.

## Manual standalone installation

For other documented stdio-compatible hosts, download the matching .tgz and `SHA256SUMS` from the release. Use the matching official Node.js 24.24.0 (full ICU 78.3 and tzdata 2026e) where possible; another runtime must pass actual self-verification:

```sh
shasum -a 256 -c SHA256SUMS
npm install -g --ignore-scripts --registry=https://registry.npmjs.org ./deepdivination-native-mcp-0.1.0-preview.10.tgz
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

Guest calculations run in the executing computer (the user’s device or an authorized AI cloud computer), not on DeepDivination’s website. Account authorization, cloud profile reads, entitlement checks and profile-management operations require network access; cloud AI may process conversation inputs and tool results. Supply an explicit IANA timezone or supported UTC offset. Restricted fixed-star/Paran references, modern I Ching commentary and Qi Men pattern data without redistribution clearance are excluded. Mechanical Qi Men charts remain available; analyses requiring omitted data are unsupported. Missing data is not zero matches. Interpretations are symbolic research and self-observation, not established scientific predictions or a basis for high-stakes decisions.
