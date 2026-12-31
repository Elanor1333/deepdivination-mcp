<p align="center">
  <a href="https://www.deepdivination.com/"><img src="https://www.deepdivination.com/favicon.svg" width="64" height="64" alt="DeepDivination"></a>
</p>

<h1 align="center">DeepDivination Local MCP &amp; Skill</h1>

<p align="center">
  <strong>English</strong> · <a href="https://github.com/Elanor1333/deepdivination-mcp/blob/main/README.zh-CN.md">简体中文</a> · <a href="https://github.com/Elanor1333/deepdivination-mcp/blob/main/skills/deepdivination/SKILL.md">SKILL.md</a>
</p>

DeepDivination provides professional Chinese, Indian and Western astrology research tools. This repository is dedicated to its local stdio MCP and AI Skill.

**[Get preview.16 (pre-release)](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.16)** · Local calculation, cloud-first account access, optional one-command installation on supported Mac Codex hosts.

**Install/upgrade discovery.** Start at the [official repository](https://github.com/Elanor1333/deepdivination-mcp) and [Releases](https://github.com/Elanor1333/deepdivination-mcp/releases). Honor an explicit version pin if available and compatible; if unavailable, explain and obtain approval before switching. Otherwise select the latest compatible published, non-draft release by version, including prereleases; the current documented release is [preview.16](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.16). A `/releases/latest` 404 does not mean there is no release. Verify matching `SHA256SUMS` (and `INSTALLER-SHA256SUMS` for the Mac installer). Do not use old digests. Existing installations do not update automatically: consult the current repository Skill when upgrading. Use compatible already registered tools first for ordinary calculations.

**Two runtime gates.** preview.16 requires Node `>=22.13` and, at MCP startup, exact IANA tzdata `2026e`. Check `node -v`, `node -p process.versions.icu`, `node -p process.versions.tz`. Node 22 is not inherently incompatible. `deepdivination verify` checks file/dependency integrity, not runtime startup. The tested Node 24.24.0 has ICU 78.3 and tzdata 2026e. If needed and permitted, obtain the exact OS/architecture binary and `SHASUMS256.txt` from https://nodejs.org/dist/v24.24.0/, verify the archive SHA-256 and the extracted binary's versions, then use that binary in a private task-local directory; no global install, sudo, trust-policy changes or unapproved download. For an existing suitable runtime, skip that step. Use the same verified binary to launch the actual guest MCP, perform `initialize` then `tools/list` via stdio, and verify a synthetic guest chart with `time_zone: "+00:00"` via `tools/call` before treating the runtime as ready. If the host cannot access GitHub/npm/Node or run a child process, identify the specific missing input/permission; with authorized file transfer use original official archives and matching checksums/integrity, never bypass policy or invent a chart.

**Preview.16:** the preferred account connection is the official HTTPS account MCP at `https://www.deepdivination.com/account/mcp`. Use it only in a compatible client with its actual production endpoint available and your explicit account approval. Calculations still run on your own trusted Mac or authorized AI computer; the account connector never computes charts. Existing traditional Native account connection and offline guest charts remain independent.

**Service compatibility is independent.** The local package and official account connector are released independently. Check actual tools and granted scopes; a local upgrade does not upgrade the service. Account connection defaults to the official service.

## Per-call chart settings

Preview.16 supports optional root `calculation_settings` beside the normal chart input or analysis conditions. Use only the running tool’s `tools/list` schema and active operation. An already installed build may need upgrading.

| Example | Add to the original tool arguments |
| --- | --- |
| Western Placidus | `{"calculation_settings":{"western":{"houseSystem":"placidus"}}}` |
| Vedic Raman | `{"calculation_settings":{"vedic":{"ayanamsa":"raman"}}}` |
| Ba Zi civil time | `{"calculation_settings":{"traditional":{"useTrueSolarTime":false}}}` |
| Human Design design time | `{"calculation_settings":{"human_design":{"designTime":{"mode":"custom_days","days":97.125}}}}` |

Only requested fields change. Omitted fields inherit Native official defaults (website tools may use current website preferences). This never edits the account, profile or homepage. Conflicting explicit and legacy parameters, unknown fields and irrelevant options are rejected.
To repeat the result, pass `result.calculation_settings ?? result.settings_used` with the same tool and inputs when the result contains supported groups. For analysis, `prepare` returns a configuration without running or saving it; pass its settings to the subsequent authorized `execute`. Read more rows using the original result reference, without settings or another calculation.
Use only settings consumed by the actual conditions: Ba Zi/Qi Men support true solar time and early/late Zi; Zi Wei only true solar time. Vedic progression settings require an actual progression mode; five-fold strength requires an applicable Tajika return or numeric strength criterion, not an ordinary Moon-return sign query. Human Design custom days accept fractions and millisecond precision only when birth and design instants are inside UTC years 0002–3997. Western transit rejects impossible Gregorian dates. Use authorized `get_analysis_capabilities` with `field:"calculation_settings"` for the applicable analysis contract.

## Batch scoring

Apply one complete scoring template to a cohort; both preparation and execution support up to 60 rules. Use one `run_single_profile_analysis` call with `version: "uap/1"`, `operation: "execute"`, `analysisKind: "score"`, the existing `scoringMode`, and `batch.source` (all, group, authorized exact profile IDs or temporary rows). Do not pass `profileId` or `logic` for a cohort. Each person and scoring recipient is evaluated independently by the same original scoring engine. No per-person authorization or chart loop.

```json
{"version":"uap/1","operation":"execute","analysisKind":"score","scoringMode":"planet","batch":{"source":{"kind":"group","group":"B"}},"conditions":[{"ref":"moon7","tech":"vedic","point":"Moon","house":"7","placementScore":{"match":1,"miss":0}}]}
```

Prepare validates unbound conditions without execution or saving. Single-profile distribution still supports one person and AND/OR. Use the existing one-task cloud bridge, then `status` only while running, and the original `request_id` and `resultRef` for numeric pages and details. Coverage remains observed-only; missing is never zero, and complex jobs remain bounded. Default all/group excludes archived copies. Existing consent and entitlements stay unchanged. Older runtimes and account services only support the schemas they actually discover. See [SKILL.md](https://github.com/Elanor1333/deepdivination-mcp/blob/main/skills/deepdivination/SKILL.md). To prepare authorization for the full batch, use the original `operation:"execute"` arguments via the actual `prepare_local_analysis` bridge. Configuration-only `operation:"prepare"` must not include bound `profileId`, `source` or `batch` where the schema forbids them. Every UAP condition needs a unique `ref`.

## Use the repository link directly

Give your AI this repository URL, ask it to read [the Skill](https://github.com/Elanor1333/deepdivination-mcp/blob/main/skills/deepdivination/SKILL.md), and state your chart request. For guest charts, the AI should finish the calculation in the current conversation: use the already available professional tools first; if those are absent, run the verified official stdio MCP in a permitted task-local directory on your computer; if that cannot run, use an authorized executable AI cloud computer instead. Each path calls the same real professional MCP tools.

**A permanent installation, global registration, account login and a new chat are not prerequisites for guest calculations.** The AI should handle the temporary runtime and tool calls itself within its permissions. Only ask you to intervene when it genuinely cannot continue.

**An ordinary mobile chat with no runnable local MCP host?** Open the [DeepDivination mobile website](https://www.deepdivination.com/) directly. A missing runtime is not a paid-entitlement error; do not repeat installation, authorization or purchase to work around it.

## What would you like to explore?

Copy the [repository URL](https://github.com/Elanor1333/deepdivination-mcp) into your AI, ask it to follow [SKILL.md](https://github.com/Elanor1333/deepdivination-mcp/blob/main/skills/deepdivination/SKILL.md), then try one of these prompts.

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

> Find the latest compatible published DeepDivination release from its official GitHub Releases, including prereleases. Download the matching macOS installer and checksum, verify both and ask for permission before running; install the complete Skill, engine and plugin together. Explain if a pinned version is unavailable.

Alternatively, download `install-deepdivination-macos.command` and `INSTALLER-SHA256SUMS` from the [pre-release](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.16), then run this once in their download directory as your normal user:

```sh
shasum -a 256 -c INSTALLER-SHA256SUMS && /bin/sh ./install-deepdivination-macos.command
```

The installer obtains the integrity-pinned runtime and dependency from official sources, installs the Skill and registers the local desktop plugin, without requiring separate npm installation or MCP registration. It does not authorize an account. Do not run with sudo. The shell installer is not a signed/notarized macOS package; checksums verify integrity, not publisher identity.

For future sessions, reload the host's tools if necessary. If the current conversation cannot reload them, the AI should still finish the current guest calculation using the task-local path in the Skill. Do not register another server or copy a second Skill. Temporary birth data does not require account connection.

The installer targets supported macOS Codex hosts. Verify the current architecture, runtime, registered stdio process and real tool calls before claiming installation success. Pure chat without subprocess access cannot run stdio; an authorized AI execution computer can run the same package without copying account credentials. This is a local package, not an app-store or remote-calculation service.

## Connect your account: cloud first

1. In a client that supports remote MCP with OAuth, add the official account connector: `https://www.deepdivination.com/account/mcp`. Verify the actual connector and authorize your own ordinary website account in its browser confirmation page. All current and future synced profiles are the disclosed read scope; event text, saved presets, official knowledge, new profiles, edits, Trash, archive copies and local-analysis delegation, and registered-module reading (when offered) require their own optional consent as applicable. Existing permissions do not silently expand. This address is the MCP protocol endpoint, not a consent link. The compatible host initiates OAuth and presents the actual authorization URL or native consent UI. If it cannot initiate consent, explain the concrete blocker rather than guessing a link. Manage or revoke grants in personal account settings on the website.
2. On your authorized AI computer, explicitly set the registered local MCP's environment to `DD_NATIVE_ACCOUNT_MODE=cloud` and restart that host. The command remains `deepdivination mcp`. For example:

```json
{"mcpServers":{"deepdivination":{"command":"/absolute/path/to/deepdivination","args":["mcp"],"env":{"DD_NATIVE_ACCOUNT_MODE":"cloud"}}}}
```

3. The remote connector handles profile discovery, account data and permitted management. For professional analysis, the local `prepare_local_analysis` tool creates a short-lived signed public challenge for the exact original analysis arguments. Relay it to remote `authorize_local_analysis`; only genuine approval returns a request ID and nonce. The original local analysis tool executes the same task using `local_authorization`, and pages use the same request ID and result reference. Do not transfer OAuth tokens, cookies or private keys; no traditional local account login is needed for this route.

The account grant continues until you revoke it, subject to current account, synchronization, scope and entitlement checks. Access tokens can expire despite ongoing consent: if an authenticated connector returns 401/invalid_token, let that same client refresh through its OAuth credential manager before retrying a read. Renew consent only if it cannot refresh or no usable credential remains, with your explicit approval. Do not transfer tokens or repeat uncertain writes. Each analysis uses a request-bound ephemeral key in the initiating process; jobs do not survive process/VM replacement. Installation and credentials persist only where the host actually supports it. Never switch modes, accounts or origins automatically; report the actual blocker.

### Traditional Native connection or recovery (optional fallback)

Only when you explicitly choose this separate account mode, or the host demonstrably cannot use the official account connector and you agree, use the traditional Native login. Ask your AI: **“Connect my DeepDivination account and give me the authorization link.”** The MCP running on your Mac or an authorized private Linux host returns an expiring official homepage link and comparison code. Open it on your phone or another trusted browser, match the code shown in the conversation, sign in or register, choose the allowed profiles and optional creation, then confirm. Return to the original MCP to verify its account status. The phone will not redirect to localhost and need not share the computer's network.

If a connection stops working, ask the same registered host to check its status. If the old authorization was rejected, explicitly ask it to reconnect. A verified account does not need a new link, and a temporary verification failure does not mean you signed out. Never share your callback URL or credentials. Use personal account settings to manage or revoke existing grants; do not treat management as a new consent link.

macOS Keychain and Linux Secret Service securely persist connections. An isolated Linux cloud host without a system vault may explicitly use `DD_NATIVE_CREDENTIAL_MODE=session`; authorization lasts only in that process, and a restart needs new consent. Never give an AI login codes, callback URLs or credentials.

**Ongoing consent.** After you explicitly choose ongoing consent on the website, the MCP authorization remains valid until revoked; ordinary website logout or browser-session expiry does not revoke it. Account eligibility, scoped profile permissions and current tool entitlements are still checked. The actual `authorization_duration: "until_revoked"` status confirms the new policy; old grants are not silently upgraded. View or revoke it in Personal account → MCP authorization management, without leaving the account dialog.

For traditional Native mode on cloud computers or cloud browsers, keep the same registered MCP and its private secure vault and durable state. Check the actual `status`, `credential_storage` and `credential_persistence` before starting a new authorization. Mac Keychain or Linux Secret Service persistence requires the same OS account and vault; container recreation requires the same private durable state and lock namespace. Explicit session-only mode needs new consent after process restart. Never store credentials in chat, plain files, environment variables or package settings.

## Available tools

Preview.16 preserves **19 guest professional calculation tools** covering Vedic and Western astrology, Ba Zi, Zi Wei, Qi Men, Human Design and Liuyao. Explicit cloud mode lists **24 local tools** (19 offline calculations + four proof-required analyses + the independent `prepare_local_analysis` tool). Traditional default mode lists **27 tools** (19 guest calculations + seven account business tools + `connect_account`), up to **32** with verified separate permissions for three profile-management tools and two restricted libraries. The independent official account MCP exposes up to **10 remote account tools** on a compatible server with the separately approved module scope (9 without it): profile query/create/update/delete/archive, preset reads, official knowledge, analysis capabilities, per-task analysis authorization, and registered modules. Remote tools do not perform calculations. Discovery does not grant access or a paid entitlement. Forced offline `DD_NATIVE_GUEST=1` exposes only the 19 guest tools. Existing installations do not update automatically; check the running host’s actual catalog.

**Ordinary charts, including transits, returns and progressions, and guest Liuyao do not require purchase.** Local MCP natal analysis, single-profile analysis, event analysis and Astro Search (and traditional Native analysis capabilities and saved-preset reads) require an active All Access entitlement (the same eligibility as unlimited saved profiles). Temporary free website Agent or analysis access does not grant those local professional tools. All Access includes single-profile analysis; no second single-profile purchase is needed. All Access includes the four analyses, expanded profile quota and Agent access, not model usage credits; see the [official Features and Pricing page](https://www.deepdivination.com/features/#pricing) for actual pricing. Only verified `payment_required` or `profile_limit_reached` results warrant the official pricing link returned by the tool. Login, consent, verification or sync failure is not a purchase requirement. Free accounts can save ten distinct profiles; temporary charts are not subject to this saved-profile quota.

### Registered modules

With an explicitly approved `modules:read` grant and a compatible account connector advertising `query_registered_modules`, use `operation: list` to see the whole permitted directory (ID, name, description, revision; no bodies). Choose the method yourself for the requested task, then `operation: get` with its exact `module_id` and listed `version`. If the version changed, list again and reselect. Do not guess identifiers or fetch every method. If nothing matches, use no module.

Modules provide methods, such as drafting a novel outline, studying natal charts, or preparing a conversation. They are not new executable tools, facts, a grant of permission, or authorization to bypass confirmation. For example, a call-preparation method cannot place an actual call. Use only the client's separately authorized tools, and never send private methods to another service. Old grants do not automatically gain the new scope; lack of module access is not a payment error or a reason to start device-code login. Traditional Native and guest modes do not provide this module reader; the cloud-mode local runtime does not duplicate the connector tool. Newly published modules can be discovered without reinstalling.

The actual connector must support this capability; tool discovery and current approved scopes remain authoritative.

### Cohort Astro Search

- Run one supported search for a selected active cohort (`all`, A–E `group`, exact `profiles` IDs) or user-supplied temporary birth records. Temporary rows are never saved or charged against the profile quota. Archived copies are excluded by default; explicitly authorized snapshot IDs may be selected.
- Use the actual discovered `run_astro_search` schema: `version:"uap/1"`, `operation:"execute"`, `batch:{source:{kind:"group",group:"B"},range:{kind:"age",from:25,to:65},axes:["age"]}`, and `conditions:[{ref:"jupiter",tech:"vedic",mode:"vedic_annual_tp",point:"Jupiter",groupBy:"House"}]` with `logic:"AND"`. Do not separately loop people, years or houses. Calendar-year or actual civil-age periods, pooled and cross-classified counts, and existing AND/OR conditions use the professional engine. See the Skill for the complete contract.
- One authorized execution; if running, query `operation:"status"` with the same `resultRef` and original authorization request, or cancel. Numeric results use the existing counts-first continuation. Report actual denominators, observations, and any partial coverage; unknown is not zero.

Compatible official account services support batch authorization; single-profile search remains available.

### Statistical results and numeric paging

- Statistical grouping and joint distributions across the four existing analysis tools. For example, combine Vedic Moon-house (`groupBy:"House"`) and Ba Zi relationships (`groupBy:"Interaction"`) in the same natal analysis without restricting to one house. Use the actual schema for each analysis; retain distinct profile/event/entity denominators and score or interval semantics.
- A large successful result can return `statisticsDelivery:"counts-first-v1"`, with numeric statistics and the exact original `resultRef`. For counts, distributions, matrices or numeric CSV, use the statistics already returned; if sufficient, do not page. If numeric rows are missing and the actual schema supports `view:"statistics"`, use it first on the same analysis tool with `operation:"page"`, the same `resultRef`, returned readPath as path, `limit=256` when supported, and nextOffset. Use only the requested `slice:[{axis:2,key:"actual key"}]`. Do not fetch `profileIds`, member names or raw evidence to derive numbers; read a specific original cell only when the user explicitly asks for those members or witnesses. Raw numerical fallback is allowed only if the verified actual schema lacks the statistics view; never fall back on timeout or error or recompute. Cloud pages use the same original approved `request_id`. Missing cells in partial or overflowed results are not known zeros; do not sum overlapping bins as distinct people. The 4 MiB per-result limit is unchanged. Existing installations do not automatically update; discover the actual tool.
- Large `query_user_profiles` timeline details can carry `timeline_page`. Continue the same `operation:"get"` and exact `profile_id` using its `next_cursor` as `timeline_cursor`, until `complete:true`. Continuations require the same live authorized source, account and disclosure rights; grant or revision changes invalidate the cursor. Independent `events:read` still controls event descriptions. old native packages get an explicit upgrade-required response rather than silently claiming a partial timeline is complete.
- No new tool names, account scopes or entitlement changes; the official account connector still provides authorization and account data, not remote analysis.

- The scoped local-analysis bridge uses the current bounded proof request and independently verified rights, entitlement, revocation and final-state checks.
- Preparing a delegated local analysis does **not** require separate Native account login, even if the local account status is not connected or awaiting approval. Invalid original analysis parameters, a timed-out response and rejected authorization are distinct outcomes. Do not start a separate device flow or replay a consumed proof to handle these errors.

### Active archives and local professional research

- Active profile discovery no longer mixes independent archive snapshots or trashed originals. Explicit archive queries or an already authorized archive-member ID read the corresponding historical snapshot without deduplicating distinct people by name.
- A narrowly scoped remote-account proof can authorize one exact local professional-analysis job. Native `connect_account` `prepare_local_analysis` produces a public signed challenge; the separately authorized official account connector verifies the real account and entitlement through `authorize_local_analysis`. The original Native tool uses `local_authorization` and computes locally. The official account connector serves compatible clients; traditional Native login and guest calculations remain separate. Never transfer OAuth credentials or treat an `allowed` hint as authority.
- Cloud and Linux background-service troubleshooting now explains checking the registered process's authorized proxy, DNS/TLS and exact official metadata and anonymous session before requesting consent again, without changing security settings automatically.

### Profiles, presets, knowledge and Liuyao

- `query_user_profiles`: paginated `list`, exact-name `find` and exact-ID `get`. A single authorized profile returns saved fields and event dates/ages/tags. Event text requires separate `events:read` approval; MBTI and Jungian functions require the existing website natal-disclosure permission. Private notes and self-described gender are not returned. Traditional Native chart tools can use an authorized profile ID directly. Cloud-mode charts use explicit temporary birth inputs from the user or the authorized connector.
- `create_user_profile`: create only on explicit request and with existing permissions; verify birth details and timezone. Only `status:saved` proves persistence; verified free-quota rejection is distinct from other failures.
- `update_user_profile`, `delete_user_profile`, `archive_user_profile`: independent write grants; existing authorizations do not silently expand. Update changes only the requested fields, deletion moves an active profile to the 30-day recoverable Trash, and archive copies an independent snapshot without moving the original or overwriting prior copies. Existing pack selection/listing needs all-profile scope and archive permission. Each proposed write requires the user’s own website review/approval, followed by checking its result using the original `request_id`.
- `query_analysis_presets`: separate consent permits reading synced presets within the authorized profile scope, with verified active All Access entitlement on traditional Native; the independent account connector uses its actual website preset entitlement. No edit or analysis run is implied.
- `get_analysis_capabilities`: discover supported currently authorized analysis modes and parameters without reading profiles or computing results.
- `query_registered_knowledge`: separate official-knowledge consent and website Agent access permit read-only access to rights-cleared original excerpts about the twelve zodiac signs in Chinese and English. This is not the complete website library; private knowledge cannot be read or edited.
- `cast_liuyao`: guest coin casting with device randomness or explicit user-provided numbers. No account or birth data is required; it returns the mechanical hexagram and actual UTC casting time without saving automatically.

### Professional chart and analysis modes

- `run_event_analysis`: 17 Western and 18 Vedic predictive modes (35 total where advertised), including solar arc, planetary returns, custom returns and direct/converse secondary, tertiary and minor progressions. Evaluate actual saved event dates, not a range scan. Unknown dates or ambiguous periods are unavailable, not negative results.
- `run_event_analysis` and `run_astro_search`: Ziwei moving auxiliary-star placements for ten stars, across decade/year/month layers; `ziweiCompound` combines two or three independent palace, convergence and moving-star conditions with AND in the same observed period. No day-layer moving-star placement.
- `run_natal_analysis` and `run_single_profile_analysis`: `ziweiCompound` combines natal palace/star conditions and convergence on the same chart, producing one count or condition score.

Existing professional tools also include:

- `run_astro_search`: predictive Western and Vedic search modes for solar arc, direct and converse secondary/tertiary/minor progressions, Mercury–Saturn returns and custom returns (according to discovered schemas). Existing annual, monthly and transit modes remain. Use prepare, execute and page in the same tool; custom instants require an explicit zone, and Vedic custom Tithi also needs a cycle unit and direction.

- `get_human_design_chart`: natal Human Design, using temporary birth details or one authorized profile; `get_human_design_transit_chart`: current or explicitly zoned instant without a birth, optionally overlaid on natal data. Transit does not alter natal type or authority.
- `get_vedic_return_progression_chart`: Tithi/Rao Tajika annual returns, Tithi monthly/custom returns, five planetary returns, solar arc and direct/converse progressions. The original natal, transit, annual and Dasa tools remain.
- `get_western_return_progression_chart`: new `custom_return`, explicit zoned instant, and lunar-cycle evidence for supported progressions. Existing return modes remain.
- `get_bazi_profile_datapoints`: optional `at` adds annual, monthly and daily flow pillars and active DaYun; omitted `at` retains natal output.
- `get_time_chart`: the native schema exposes `tech: "qimen"` only; supply longitude, IANA/UTC zone and the requested instant (or current time), without a birth record.

If the matching versioned release assets are not yet available, do not install; never substitute a previous version’s checksums.

## Manual standalone installation

For other stdio-compatible hosts, satisfy both runtime gates above and download the chosen official version's matching .tgz and `SHA256SUMS`. For a one-off guest task, use a private task directory and temporary HOME/cache with the compatible verified Node on PATH; no global install or registration:

```sh
shasum -a 256 -c SHA256SUMS
npm install --prefix ./runtime --ignore-scripts --no-audit --no-fund --registry=https://registry.npmjs.org ./deepdivination-native-mcp-0.1.0-preview.16.tgz
DD_NATIVE_GUEST=1 ./runtime/node_modules/.bin/deepdivination verify
```

Follow the [Skill's actual guest stdio handshake and chart test](https://github.com/Elanor1333/deepdivination-mcp/blob/main/skills/deepdivination/SKILL.md#task-scoped-guest-recipe-for-maclinux-or-an-approved-cloud-computer). Only for explicitly requested persistent installation with host permission, use:

```sh
shasum -a 256 -c SHA256SUMS
npm install -g --ignore-scripts --registry=https://registry.npmjs.org ./deepdivination-native-mcp-0.1.0-preview.16.tgz
deepdivination verify
```

On Linux, use `sha256sum -c SHA256SUMS`. The first install fetches the exact separate `astronomy-engine@2.1.19` dependency from official npm; it is not bundled. To install offline, supply an authorized original upstream tarball and install both archives with `npm install -g --offline --ignore-scripts`. A separately installed runtime must be registered with the desktop client's absolute executable path and the single argument `mcp`. For Codex, only if not already registered by the installer:

```sh
codex mcp add deepdivination -- "$(command -v deepdivination)" mcp
codex mcp get deepdivination
```

Traditional Linux account mode may use the original `deepdivination login` flow. Cloud mode uses the separate official connector, not local login. Windows guests remain available according to the supported runtime. Do not confuse a temporary, restricted shell with the registered desktop process.

## AI Skill and scope

[SKILL.md](https://github.com/Elanor1333/deepdivination-mcp/blob/main/skills/deepdivination/SKILL.md) contains tools, parameter examples, account recovery and consent rules. The Skill alone does not install or calculate anything. The actual tool catalog and schema are authoritative.

Guest calculations run on the executing computer, not the DeepDivination website. Account authorization, cloud profile reads, entitlements and management require network access; cloud AI may process conversation inputs and tool results. Supply IANA time zone or explicit UTC offset. Use only declared tools. `reference_data_unavailable`, unsupported operations and partial observations are not negative findings; preserve valid returned data, never reconstruct missing reference tables or bypass declared rights. Mechanical Qi Men chart calculations remain available. Results are symbolic research, not scientific predictions or a basis for high-stakes decisions.
