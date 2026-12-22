---
name: deepdivination
description: Use the installed local DeepDivination MCP for BaZi, Zi Wei Dou Shu, Qi Men Dun Jia, Vedic or Western astrology charts, eligible analyses, chart comparisons, and explicitly requested account connections or profile creation.
---

# DeepDivination

DeepDivination is a research platform for Chinese, Indian and Western astrology. This skill uses the local stdio MCP running on the user's device. Download the [local MCP public preview v0.1.0-preview.3](https://github.com/Elanor1333/deepdivination-mcp/releases/tag/v0.1.0-preview.3) and follow the [verified installation and checksum instructions](../../README.md). Installing the Skill alone does not install the engine. The current host's actual local tool catalog and schemas are authoritative.

## 1. Connect to the local MCP

Use Codex, Claude Code, or another compatible desktop host that starts the installed DeepDivination process on the user's computer. If the host does not expose the local tools, explain how to install or reconnect from the verified instructions. A cloud-only client cannot start a local process just by opening an HTTPS URL. Do not simulate a calculation, use unrelated tools, or call hidden APIs. Keep subject, settings and result references consistent throughout a task.

## 2. Local MCP: guest and account modes

For Codex, after installing the runtime, the user should run `codex mcp add deepdivination -- "$(command -v deepdivination)" mcp` and `codex mcp get deepdivination` in their normal terminal, then start a new Codex conversation. Use the registered host tools directly. Do not simulate a local MCP connection by spawning temporary stdio scripts in a restricted terminal; that can make valid OS credentials invisible. If the professional catalog unexpectedly contracts to 14 tools, check the normal-terminal `deepdivination status` diagnostic before asking the user to reauthorize. Never pass `DD_NATIVE_GUEST=1` when the user wants account-connected tools.

- **Guest mode:** supply temporary birth data. The 14 professional chart tools below calculate locally and do not require a DeepDivination account or open browser page.
- **Account mode:** for an explicit user request to connect their own account on macOS, call `connect_account` with `{"action":"begin"}`. If the response provides a link, give only that returned official short-lived homepage link to the user. If it returns `already_connected`, no new authorization is needed; `existing_connection_not_replaced` does not establish a working connection. Check status before advising the user. Never present the static connection management page as a new authorization link. They must open it on the same Mac, sign in or register normally, select all or specific synced profiles and optional creation permission, and confirm personally. No additional MCP verification code is required; normal website sign-in verification still applies. Keep the registered local process running. Use `{"action":"status"}` and rediscover tools after the user approves; a link or browser redirect is not proof of connection. `{"action":"cancel"}` only cancels the pending attempt and does not revoke an existing grant. Never silently replace an account or request passwords, codes, token values or callback URLs. CLI alternative: `deepdivination login --link`; Linux uses the original `deepdivination login`. Windows remains guest-only. Temporary birth inputs still work after connection.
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

These are the 14 local basic professional tools. The local MCP supports 14–19 professional tools and an independent account manager by default. The actual discovered schema determines the allowed operations, keywords, optional fields, and input format. For example, use `verbose` where declared for extended natal details, rather than inventing fields.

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
- [Manage local MCP account connections (not a remote MCP endpoint)](https://www.deepdivination.com/native/)
