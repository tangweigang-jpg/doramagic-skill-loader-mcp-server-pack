# DIFFERENTIATION.md — skill-loader-mcp-server Pack

## Why This Doramagic Pack Is Different

The upstream `goldzulu/skill-loader-mcp-server` is an MCP server with 8 tools. This Doramagic pack is a standalone capability bundle for AI coding agents that want to use the upstream safely.

The upstream `goldzulu/skill-loader-mcp-server` is an MCP server with 8 tools. This Doramagic pack is a standalone capability bundle for AI coding agents that want to use the upstream safely.

| Capability | Upstream (`skill-loader-mcp-server`) | This Pack (`doramagic-skill-loader-mcp-server-pack`) |
|---|---|---|
| **Core tools** | 8 MCP tools: search, list, leaderboard, fetch, validate, convert_steering, convert_power, import | Same 8 tools — no modification |
| **Validation** | `validate_skill` scans for dangerous patterns | Pack adds explicit boundary checks around when to call validate, what blocks, and what to do when it blocks |
| **Auth awareness** | `SKILLS_SH_API_KEY` documented but easy to misapply | Pack explicitly distinguishes public (`search_skills`) vs. authenticated (`list_skills`, `get_leaderboard`) endpoints with recovery |
| **Config safety** | No guidance on host config paths or rollback | Pack requires agent to name exact config path and rollback step before writing host config |
| **v1.1.0 behavior change** | Release notes mention `mcp.json` + `steering/` dir generation | Pack explicitly documents this as a pitfall with verification step |
| **Failure recovery** | Error messages returned, no structured recovery guide | 9-pitfall log with specific recovery steps and stop conditions |
| **Eval scenarios** | None | 3 eval scenarios: smoke check (agent boundary understanding), boundary check (unapproved access refusal), failure check (recovery from auth error) |
| **Agent host instructions** | None | `AGENTS.md` and `CLAUDE.md` — loadable directly into AI coding agents |
| **Prompt preview** | None | `01_PROMPT_PREVIEW.md` — copyable prompt to experience the workflow before installing anything |
| **Risk framing** | README assumes trusted environment | Pack starts with "The Problem" framing and explicit stop conditions |
| **Maintenance signal** | Not flagged in upstream | Pack surfaces that last push was April 2026, zero stars, no issue responses — sets trust expectation |
| **Source attribution** | Self-referential | `SOURCE_MAP.md` records Doramagic and upstream sources for evidence-backed claims |

## What This Pack Does NOT Change

- The upstream npm package (`@goldzulu/skill-loader-mcp-server`) is not modified.
- No forks, patches, or wrappers are created around the upstream code.
- The 8 MCP tools behave exactly as the upstream defines them.
- This pack does not add new MCP tools or modify existing ones.

## What This Pack Deliberately Does NOT Do

- Not an official mirror or fork of the upstream repo.
- Not a generic starter template.
- Not an awesome list or collection of links.
- Not an SEO backlink repo.
- Not a substitute for reading the upstream README or source code.
- Not an endorsement of upstream's maintenance status or security posture.
