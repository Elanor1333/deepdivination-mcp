---
name: deepdivination
description: Use when the user asks to calculate or research a BaZi, Zi Wei Dou Shu, Qi Men Dun Jia, Vedic or Western astrology chart, investigate a DeepDivination profile, compare charts, analyze events or astrological patterns, or connect DeepDivination to an AI client.
---

# DeepDivination

Use the DeepDivination local MCP to calculate Chinese, Indian and Western astrology charts on the user's computer. Use the professional tools actually discovered by the registered desktop host. The Skill is guidance; it is not the calculation engine.

## 1. Execute the user's chart request, not an installation tutorial

Treat a request containing the official repository URL, instructions to read its SKILL.md, and a concrete chart question as a request to **perform the chart calculations**. Read this file and keep the original question in view. Do not copy the fetched Skill into the user's home before installation; the installer supplies its matching Skill.

Follow these steps in order:

1. **Check the current registered tools.** Discover the local DeepDivination MCP tools in the current host. If the requested tools are present, call them directly now; skip installation, registration, account setup and new-session advice. Successful tool results establish that the local MCP is working, not that a cloud account is connected. The host's similarly named or unrelated tools are not substitutes for these professional tools. If only some requested tools are available, execute those and preserve their actual results while resolving the missing tools.
2. **If tools are absent, determine whether the local plugin is already installed.** On the actual Mac that runs the AI host, check the supported desktop plugin registry and local MCP configuration, without reading credentials or unrelated tools. If it is already installed, do not reinstall or register again; use the host's supported local-session reload/new-session workflow while preserving the user's original question. A cloud-only host cannot run this local installation.
3. **If the local plugin is not installed and the user is on a supported Mac host, complete the installation for them.** Obtain approval for this single normal-user installation action. In a private temporary download directory, fetch `install-deepdivination-macos.command` and `INSTALLER-SHA256SUMS` from the [official preview.4 release](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.4), check the SHA256, and run the checked installer as the current desktop user. The published installer SHA256 is `1b504a47a1d4a0e766c662b27cea6b8ca60d28ab8f2924ecc579e8ead2c20d43`.

   Use the host's permitted terminal/action interface to do this work. Do not hand the user a multi-step setup tutorial when you can execute it with their approval. Never run an unverified download, use sudo, bypass a permission decision, separately execute npm install, copy the Skill, or call `codex mcp add` for the installer-managed plugin. The installer prepares the runtime, Skill and plugin registration together; it does not authorize an account.
4. **Continue the original task after installation.** Start/reload a local conversation using the host's supported capability when available, carrying the same chart request forward. Discover the actual professional MCP tools in that conversation. If the host cannot load new tools into the existing conversation and cannot continue it automatically, tell the user the one required action: open a new local conversation and paste the single copy-ready continuation prompt you provide, preserving the original date, time, birthplace, gender and requested chart systems. Do not make the user find commands or re-enter the facts. Do not claim installation alone made tools available; do not launch an ad hoc stdio subprocess or shell calculator to simulate the connected host.
5. **Make the requested MCP calls.** For a request to calculate Ba Zi, Western, Vedic, Zi Wei and Qi Men charts for a named date, time, birthplace and gender, use guest temporary birth data; no account connection or new saved profile is required. Resolve the named birthplace to verified coordinates and the historically appropriate IANA timezone or offset; use the exact supplied date, time and gender. Ask only if location or another required fact cannot be resolved reliably. Resolve geography using only the place name, without sending the user's birth date, time, gender or profile information to a location service. If using a verified city-center reference rather than an exact birthplace, show that assumption with the result. Use the same birth inputs across all five calls, following each discovered tool's actual schema:

   | Requested system | Local MCP tool |
   | --- | --- |
   | 八字 / Ba Zi | `get_bazi_profile_datapoints` |
   | 西占 / Western | `get_western_natal_chart` |
   | 印占 / Vedic | `get_vedic_profile_datapoints` |
   | 紫微 / Zi Wei | `get_ziwei_profile_datapoints` |
   | 奇门 / Qi Men | `get_qimen_profile_datapoints` |

   Report the results returned by each call, including any calculation conditions and errors. Do not invent chart data, silently substitute other tools or report successful calculations that did not run.

## 2. Local MCP: guest and account modes

For manual standalone installations only (not the installer-managed plugin), register the executable according to the verified README instructions if it is not already registered, then start a new local conversation. Use the registered host tools directly. Do not simulate a local MCP connection by spawning temporary stdio scripts in a restricted terminal; that can make valid OS credentials invisible. If the professional catalog unexpectedly contracts, use the registered host's `connect_account` status first. A list of 14 professional tools alone does not establish whether the account is connected. Never pass `DD_NATIVE_GUEST=1` when the user wants account-connected tools.

- **Guest mode:** supply temporary birth data. The 14 professional chart tools below calculate locally and do not require a DeepDivination account or open browser page.
- **Account mode:** for an explicit user request to connect their own account on macOS, call `connect_account` with `{"action":"begin"}`. Give only the returned official short-lived homepage link to that user. They must open it on the same Mac, sign in or register normally, select all or specific synced profiles and optional creation permission, and confirm personally. No additional MCP verification code is required; normal website sign-in verification still applies. Keep the registered local process running. Use `{"action":"status"}` and rediscover tools after the user approves; a link or browser redirect is not proof of connection. `{"action":"cancel"}` only cancels the pending attempt and does not revoke an existing grant. Never silently replace an account or request passwords, codes, token values or callback URLs. CLI alternative: `deepdivination login --link`; Linux uses the original `deepdivination login`. Windows remains guest-only. Temporary birth inputs still work after connection.
- **Recovery on a runtime whose discovered schema includes `reconnect`:** Use `connect_account {"action":"status"}` in the same registered host. `connected` / `already_connected`: continue, no website or new link is needed. `verification_unavailable`: retry when the network and credential store are available; do not log out or substitute a new account. `no_visible_credentials`: check the registered host and OS account; this is not proof of revocation. If the user wants a first connection, use `begin`. `reauthorization_required`: the issuer rejected the saved refresh credential; the cause need not be user revocation. On the user's explicit request to reconnect, call `{"action":"reconnect"}` and show only its actual returned link. On supported macOS hosts no terminal logout is required. Never give the static connections-management page in place of a link, expose account IDs, or assume a browser tab and this local host have the same identity. Old runtimes may lack the recovery action; explain the version limitation rather than simulating it.
- The 14 basic professional tools remain available. Account authorization may add zero to five professional tools (14–19), plus one independent account-management tool `connect_account` by default (15–20 total). Explicit `DD_NATIVE_GUEST=1` is strictly offline and exposes only 14 professional tools. Do not assume login unlocks every analysis. Re-read the actual catalog after connection, logout or a permission change.

The public preview uses the local engine and an exact external dependency, `astronomy-engine@2.1.19`, installed from official npm on first installation, or supplied separately by the user for an offline install. After installation, guest calculations run offline. An explicit time zone or UTC offset is required; restricted fixed-star/Paran material, modern I Ching commentary and unverified Qi Men pattern data are not included. Mechanical Qi Men chart computation is available, but analyses that require missing star data or Qi Men conditions are explicitly unsupported. Do not treat missing data as a negative result. Retrieving cloud profiles, checking account rights and saving a new profile require network access. A cloud-hosted AI may receive the information sent in its conversation and tool results, even when calculation is local.

## 3. Choose a professional tool

### Vedic astrology

| Tool | Use |
| --- | --- |
| `get_vedic_profile_datapoints` | Natal D1 and supported divisional charts such as D9/D10; chart placements and details. |
| `get_vedic_profile_transit` | Transits for a natal subject at the requested time. |
| `query_vedic_dasa` | Dasa periods at a date or the supported reverse period query. |
| `get_vedic_annual_chart` | Annual Tithi Pravesha chart. |

### Western astrology

| Tool | Use |
| --- | --- |
| `get_western_natal_chart` | Natal planets, signs, houses, aspects and supported details. |
| `get_western_relationship_chart` | Two-subject relationship charts; select a supported method. |
| `get_western_transit_chart` | Transits and natal/transit cross-aspects. |
| `get_western_return_progression_chart` | Supported returns, solar arc and progressions. |
| `query_western_time_lords` | Greek decennials, Firdaria, annual profections and zodiacal releasing. |
| `analyze_astro_travel_locations` | Astrocartography and relocation location analysis or comparison. |

### Chinese astrology

| Tool | Use |
| --- | --- |
| `get_bazi_profile_datapoints` | Four Pillars, Day Master and related BaZi chart data. |
| `get_ziwei_profile_datapoints` | Zi Wei Dou Shu chart and supported time layers. |
| `get_ziwei_convergences` | Zi Wei transformation relationships and convergence paths. |
| `get_qimen_profile_datapoints` | Natal/lifetime Qi Men Dun Jia chart. |

These are the 14 basic professional tools. The actual discovered schema determines the allowed operations, keywords, optional fields, and input format. For example, use `verbose` where declared for extended natal details, rather than inventing fields.

## 4. Supply the right subject

For a local single-subject chart, pass exactly one of:

- `birth`: temporary birth information, including Gregorian date (`YYYY-MM-DD`), local time (`HH:mm` or `HH:mm:ss`), latitude `lat`, longitude `lon`, and IANA `time_zone` or an explicit UTC offset. Supply gender where required by the selected technique.
- `profile_id`: exact authorized profile ID, preferred if known.
- `name`: an exact, uniquely identifiable authorized profile name.

Example using fictional birth information:

```json
{
  "birth": {
    "date": "1991-06-12",
    "time": "11:35",
    "lat": 31.23,
    "lon": 121.47,
    "time_zone": "Asia/Shanghai",
    "gender": "F"
  }
}
```

Use this input for `get_bazi_profile_datapoints` or another compatible local tool, adding only parameters that its schema declares. For relationships, use `subject_a` and `subject_b`, each containing exactly one of the above source selectors. They can independently use a temporary birth or an authorized cloud profile.

If a date, local birth time, coordinates or timezone is missing or ambiguous, clarify the missing fact or obtain its verified geographic value through an available location source. For a repeated daylight-saving time, ask which occurrence is meant if necessary. Never invent geographic coordinates, birth precision, timezone corrections or a profile identity. On name ambiguity, return only the necessary authorized candidates and ask the user to choose. Resolve "me" only when the identity is explicitly known.


## 5. Analysis and creation after authorization

| Tool | Use |
| --- | --- |
| `run_natal_analysis` | Research a set of authorized natal profiles against specified conditions. |
| `run_single_profile_analysis` | Run the supported analysis of one authorized profile. |
| `run_event_analysis` | Analyze eligible authorized event records and their astrological conditions. |
| `run_astro_search` | Search a specified time range for supported astrological configurations. |
| `create_user_profile` | Explicitly create a new cloud-synced profile when the user requests it and grants create permission. |

For the four analysis tools, use the declared professional schema:

1. Use `operation: "prepare"` to validate and prepare editable conditions without calculating or saving a preset.
2. Use `operation: "execute"` when the user actually asks to calculate and the required subject, time range and conditions are clear.
3. Use the actual result first. If a local response supplies a `resultRef` and indicates omitted details, retrieve them through the **same** analysis tool using `operation: "page"` and only the declared pagination inputs. Never rerun an analysis merely to read further pages.
4. Report the actual analyzed count, denominators, coverage and any partial or missing data. Zero hits in incomplete coverage do not establish absence. A prepared configuration is not a computation result.

Only create a profile on an explicit user request. For a local create call, supply a new UUID `request_id` for the logical creation and reuse that ID on uncertain retries. Show success only when the tool confirms the profile was saved. Drawing a chart does not mean saving it. Do not silently create a profile, edit or delete a record, save an analysis preset, or change permissions on the user's behalf.

## 6. Result handling

- State the technique, relevant calculation conditions and actual result. Distinguish a chart fact, a statistical finding and an interpretive hypothesis.
- Use the existing result rather than guessing missing data or fabricating a chart; do not retry a denied call under another identity.
- On missing authorization, ask the user to reconnect or select a permitted profile. When local calculations are possible, offer the temporary-input alternative. If the local engine fails, explain the error instead of silently substituting a server calculation.
- Interpret astrological or numerological results as symbolic research, not scientifically established predictions or a basis for medical, legal or high-stakes financial decisions.
- Return only the information needed for the user's question, and keep private account data out of public repositories, logs and unrelated services.

## References

- [DeepDivination](https://www.deepdivination.com/)
- [Project Skill repository](https://github.com/Elanor1333/deepdivination-mcp)
- [Manage existing local MCP account connections](https://www.deepdivination.com/native/oauth/connections)
