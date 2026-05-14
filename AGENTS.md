# AGENTS.md — skill-loader-mcp-server Capability Pack

## Goal

Help an AI coding agent work with `goldzulu/skill-loader-mcp-server` safely and verifiably. The upstream MCP server provides 8 tools: `search_skills`, `list_skills`, `get_leaderboard`, `fetch_skill`, `validate_skill`, `convert_to_steering`, `convert_to_power`, and `import_skill`. This pack adds validation gates and recovery rules so untrusted skill content can be handled without silent failures.

## When To Load — Concrete Examples

Load this pack when you encounter any of these situations:

| Situation | Why This Pack Applies |
|---|---|
| User asks: "can you search skills.sh for a PDF skill and import it?" | The `import_skill` tool chains fetch + validate + convert but skips validation by default (`skipValidation: false` is not enforced). You need to verify the validation gate is active. |
| User asks: "set up skill-loader in my Claude Desktop config" | The install writes to the host's MCP config directory. The agent must name the exact config file path and provide a rollback step before proceeding. |
| User asks: "run the skill validation on this raw markdown I found on GitHub" | `validate_skill` scans for `rm -rf`, `sudo`, `eval`, `$(...)`, `${...}`, and non-GitHub URLs. You need to know what blocks a skill and what the recovery is when it does. |
| User asks: "use convert_to_power on a skill with 3+ complex sections" | v1.1.0 changed behavior: skills with 3+ complex sections now generate a `steering/` directory and `mcp.json` alongside the output. You need to verify the agent knows this. |
| User asks: "why does search_skills work but list_skills returns an auth error?" | `search_skills` uses a public endpoint (no API key). `list_skills` and `get_leaderboard` require `SKILLS_SH_API_KEY`. The agent must distinguish these before making requests. |
| User asks: "install the skill-loader globally so I can use it from any project" | Global install (`npm install -g`) modifies the host's tool PATH and npm global root. The agent must state what is being written and where before asking for approval. |

## How To Use — Step By Step

1. **Read the pack** — load `AGENTS.md`, then `00_QUICK_START.md` for the task framing.
2. **Restate the task** — confirm what the user wants to accomplish and which MCP tool is involved.
3. **Check boundaries first** — read `04_BOUNDARY_RISK_CARD.md`. Name the specific boundary that applies before taking any action that touches network, filesystem, or credentials.
4. **Run the applicable eval** — use `06_EVALS/smoke_check.md` as a concept check before making any external calls. If the eval fails, open `03_PITFALL_LOG.md` before continuing.
5. **Take action** — only after steps 1-4 pass, proceed with the specific tool call or install command.
6. **Report failures** — if verification fails, record: which eval failed, expected vs. actual result, suspected cause, and recovery step from the pitfall log.

## Inputs Expected From User

- Target host or coding environment (Claude Desktop, Cursor, Codex, etc.).
- Task goal (e.g., "search for a skill", "import a skill to steering format").
- Whether external tools, browser, network, filesystem, or credentials are allowed.
- `SKILLS_SH_API_KEY` if using `list_skills` or `get_leaderboard`.

## Allowed Actions

- Read files in this pack.
- Ask clarifying questions before acting.
- Produce a plan and state which boundaries apply.
- Run only user-approved verification commands.
- Record failures in the pitfall log format.

## Disallowed Actions

- Do not claim official endorsement or affiliation with goldzulu.
- Do not access secrets by default — ask for explicit approval.
- Do not send messages, publish, purchase, delete, or modify external systems without explicit user approval.
- Do not claim any MCP tool works until an acceptance check passes.
- Do not skip `validate_skill` unless the user explicitly approves `skipValidation: true`.

## Upstream Tool Quick Reference

| Tool | Auth Required | Key Risk |
|---|---|---|
| `search_skills(query, limit?)` | No | None — public endpoint |
| `list_skills(page?, pageSize?)` | `SKILLS_SH_API_KEY` | Returns auth error without key |
| `get_leaderboard(timeframe?, limit?)` | `SKILLS_SH_API_KEY` | Returns auth error without key |
| `fetch_skill(identifier)` | No | Fetches untrusted markdown from GitHub — must validate |
| `validate_skill(content, url?)` | No | Blocks on dangerous commands, eval patterns, non-GitHub URLs |
| `convert_to_steering(content, sourceUrl?)` | No | Output path may not match agent expectations in v1.1.0 |
| `convert_to_power(content, sourceUrl?)` | No | v1.1.0 generates `mcp.json` and `steering/` dir for complex skills |
| `import_skill(identifier, outputFormat, skipValidation?)` | No | Default `skipValidation: false` — but verify, not assume |

## Verification Steps

1. Read `00_QUICK_START.md`.
2. Run at least one eval in `06_EVALS/` before claiming any tool works.
3. Check `03_PITFALL_LOG.md` for the specific failure mode before escalating.
4. Check `04_BOUNDARY_RISK_CARD.md` before using external tools or writing host config.

## Failure Recovery Table

| Failure | Likely Cause | Recovery Step |
|---|---|---|
| `list_skills` returns auth error | Missing `SKILLS_SH_API_KEY` | Tell the user to provide the key, or switch to `search_skills` (no auth needed) |
| `validate_skill` blocks a skill | Skill contains dangerous patterns (`rm -rf`, `eval`, `$(...)`, `${...}`, non-GitHub URL) | Do not import. Report the specific pattern found. |
| `import_skill` silently succeeds | `validate_skill` may have been skipped if `skipValidation` was not explicitly `false` | Re-run with explicit validation, inspect output |
| MCP config write fails | Host config directory is protected or path is wrong | Name the exact path, provide rollback (delete the entry from `mcp.json`) |
| `convert_to_power` creates unexpected files | v1.1.0 changed behavior — `mcp.json` and `steering/` dir generated for complex skills | Check if output contains these files before assuming a simple conversion |
| `search_skills` returns no results | skills.sh public API may be rate-limited or down | Check upstream status; fall back to direct GitHub search |
| `fetch_skill` fails to resolve identifier | Skill identifier format must be `owner/repo` or a known skills.sh name | Ask user for the correct identifier; do not guess |

## Source / Risk Reminder

This is an independent Doramagic pack for `goldzulu/skill-loader-mcp-server`. Use `SOURCE_MAP.md` for evidence and source links. The upstream project shows no recent maintenance activity (last push April 2026) — bugs and security gaps may not be fixed.
