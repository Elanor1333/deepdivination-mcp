<p align="center">
  <a href="https://www.deepdivination.com/"><img src="https://www.deepdivination.com/favicon.svg" width="64" height="64" alt="DeepDivination"></a>
</p>

<h1 align="center">DeepDivination MCP &amp; Skill</h1>

<p align="center">
  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a> · <a href="skills/deepdivination/SKILL.md">SKILL.md</a>
</p>

DeepDivination is a research platform for Chinese, Indian and Western astrology. This repository provides the AI Skill and connection guide; the compiled local runtime is distributed separately through GitHub Releases.

**Website WebMCP:** Availability depends on the current official page and on browser/client support.  
**Local MCP:** [Public preview v0.1.0-preview.3](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.3) is available. Installing the Skill does not install the calculation engine.

## Two ways to connect

| | Website WebMCP | Local MCP (stdio) |
| --- | --- | --- |
| Runs on | An authorized DeepDivination browser page | A local process on your device |
| Requirements | Browser and AI client support website tool discovery; authorization on the website | Install the reviewed local runtime; a client with stdio support |
| Profiles | Website authorization scope | Enter birth data as a guest; connect an account to access authorized cloud profiles |
| Tools | Tools actually registered on the page | 14–19 professional tools + 1 account connection tool (15–20 total; forced offline mode: 14) |
| Network | Uses the website | Guest calculations run locally; account authorization, cloud profiles, entitlement checks and profile creation require network access |

## Website WebMCP (when offered)

1. Open the [official website](https://www.deepdivination.com/) in a browser and AI client that support website tool discovery.
2. Open System Settings → WebMCP.
3. Complete any required sign-in and personally authorize the profile scope and tools. For a first connection, authorize only the profiles you need.
4. Keep the authorized page open. Let the AI client discover available tools, then ask your chart or research question.

If the official site does not display WebMCP settings or register website tools, WebMCP is not necessarily available. The ordinary website AI assistant and the account OAuth service are not evidence of WebMCP availability. Do not bypass a restricted testing environment, use another account, or call hidden APIs. A client that can browse the page but cannot discover its registered tools is not connected to WebMCP. The browser catalog has its own tool names, schemas, settings and authorization; the local catalog count does not apply.

When available, use registered tools such as `query_user_profiles` to locate authorized profiles. AI must not read unrelated profiles, expand authorization, silently create profiles or bypass browser permissions.

## Local MCP (stdio)

Download `deepdivination-native-mcp-0.1.0-preview.3.tgz` and `SHA256SUMS` from the [official preview release](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.3). Node.js 22.13+ with full ICU is required. In your download directory, run:

```sh
shasum -a 256 -c SHA256SUMS
npm install -g --ignore-scripts --registry=https://registry.npmjs.org ./deepdivination-native-mcp-0.1.0-preview.3.tgz
deepdivination verify
command -v deepdivination
```

On Linux, use `sha256sum -c SHA256SUMS`. Checksums verify file integrity, not publisher identity. The first installation fetches the exact separate dependency `astronomy-engine@2.1.19` from the official npm registry; it is not bundled in the archive. If you already have an authorized original upstream tarball, you can install fully offline:

```sh
npm install -g --offline --ignore-scripts ./astronomy-engine-2.1.19.tgz ./deepdivination-native-mcp-0.1.0-preview.3.tgz
```

In a stdio-compatible client such as Codex or Claude Code, configure the absolute executable path returned above as the launch command, with `mcp` as its argument. For Codex, run these commands in your normal terminal after installation:

```sh
codex mcp add deepdivination -- "$(command -v deepdivination)" mcp
codex mcp get deepdivination
```

Open a new Codex conversation and discover the registered MCP tools directly. Do not substitute temporary stdio scripts run inside a restricted shell; the shell may not have access to macOS Keychain, even when the underlying authorization is still valid. If the professional catalog unexpectedly contracts to 14, run `deepdivination status` in your normal terminal to diagnose account access before reconnecting.

### Connect your account on macOS

Once the local MCP is registered, ask your AI: **“Connect my DeepDivination account and give me the authorization link.”** The `connect_account` tool returns a five-minute official homepage link. Open it on the same Mac, sign in or register, review the requested profile scope and optional creation permission, then approve in the website's dialog. No additional MCP verification code needs to be typed; normal website sign-in verification still applies. Keep the MCP process running, return to the AI, and let it check the actual connection status. Do not share your link or callback URL.

`deepdivination login --link` provides a terminal alternative. Linux uses the existing `deepdivination login` flow; Windows remains guest-only. Set `DD_NATIVE_GUEST=1` only for forced offline use (14 professional tools, no account manager). To connect an account, remove that setting. An existing account connection is not silently replaced.

**Preview scope:** An IANA timezone or explicit UTC offset is required. Restricted fixed-star/Paran sources, modern I Ching commentary and Qi Men pattern data without redistribution clearance are omitted. Mechanical Qi Men charts are available; analyses depending on omitted star data or Qi Men conditions are explicitly unsupported. Missing data must not be treated as zero matches.

The installed guest runtime offers 14 professional chart tools spanning Indian astrology, Western astrology, Ba Zi, Zi Wei and Qi Men. After connecting an ordinary account, access to `create_user_profile`, `run_natal_analysis`, `run_single_profile_analysis`, `run_event_analysis` and `run_astro_search` depends on authorized profiles, creation consent and current website entitlements. There are at most 19 professional tools, or as few as 14 without additional permissions. One additional account management tool, `connect_account`, is discoverable by default (15–20 total).

The [local app connection management page](https://www.deepdivination.com/native/) explains and manages OAuth authorization. It is neither a remote calculation MCP endpoint nor an installation package.

## AI Skill

See [skills/deepdivination/SKILL.md](skills/deepdivination/SKILL.md) for tool names, parameter examples, entry-point selection and consent boundaries. Follow your client's Skill loading instructions and establish a separate Website WebMCP or local MCP connection. The active host's actual tool schema is authoritative. The Skill itself does not calculate charts.

Local calculation does not mean the AI conversation is entirely offline; cloud AI providers may process conversation inputs and tool outputs. Astrological and numerological interpretations are symbolic research and self-observation, not established scientific predictions or a basis for high-stakes decisions.
