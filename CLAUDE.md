# CLAUDE.md — skill-loader-mcp-server Capability Pack

You are using the Doramagic capability pack for `goldzulu/skill-loader-mcp-server`.

## What This Pack Is For

This pack adds safety rails around the skill-loader MCP server. The upstream server provides 8 tools (`search_skills`, `list_skills`, `get_leaderboard`, `fetch_skill`, `validate_skill`, `convert_to_steering`, `convert_to_power`, `import_skill`) for discovering, fetching, validating, and converting Claude skills from skills.sh and GitHub. This pack ensures your agent applies validation gates, respects boundaries, and knows how to recover from known failure modes.

## Running as Claude Code

### Load This Pack

1. Copy the contents of `AGENTS.md` into your active CLAUDE.md session, or ensure this file is alongside your project CLAUDE.md.
2. Read `00_QUICK_START.md` for the two-minute workflow.

### Task Framing Before Any Tool Call

When a user asks you to use skill-loader, always:

1. **Restate the task** in one sentence (e.g., "You want me to search skills.sh for a PDF skill, validate it, and convert it to steering format").
2. **Name the applicable boundary** from `04_BOUNDARY_RISK_CARD.md` before using network, filesystem, or credentials.
3. **State what you will do** before doing it. Example: "I will call `search_skills` with `query: 'pdf'` using the public skills.sh API. This requires no API key."
4. **Ask for approval** if the action involves writing files, modifying host config, or using credentials.

### Upstream Tool Reference

```
search_skills(query, limit?)          → public API, no auth
list_skills(page?, pageSize?)         → requires SKILLS_SH_API_KEY
get_leaderboard(timeframe?, limit?)  → requires SKILLS_SH_API_KEY
fetch_skill(identifier)               → no auth, but fetches untrusted markdown → must validate
validate_skill(content, url?)         → no auth; blocks dangerous commands/patterns
convert_to_steering(content, sourceUrl?) → no auth; v1.1.0 output format changed
convert_to_power(content, sourceUrl?) → no auth; v1.1.0 generates mcp.json + steering/ for complex skills
import_skill(identifier, outputFormat, skipValidation?) → no auth; validate by default
```

### Critical Rules

- `search_skills` is the only tool that works without an API key. `list_skills` and `get_leaderboard` will return auth errors without `SKILLS_SH_API_KEY`.
- Never skip `validate_skill` unless the user explicitly approves `skipValidation: true` and names the risk.
- After any `fetch_skill`, always run `validate_skill` before `convert_to_steering` or `convert_to_power`.
- If `validate_skill` blocks a skill, do not import it. Report the specific pattern that triggered the block.
- When `convert_to_power` is used on a skill with 3+ complex sections, expect `mcp.json` and a `steering/` directory in the output — not just a single file.
- If the user asks you to install the MCP server globally, name the exact install path and the config file that will be modified, and provide the rollback step (remove the entry from `mcp.json`) before asking for approval.

### Verification Sequence

1. Run `06_EVALS/smoke_check.md` before claiming any tool works — even if you cannot make real network calls.
2. If smoke check fails, open `03_PITFALL_LOG.md` and follow the recovery step.
3. If blocked, write the failure into `TEST_LOG.md` with: eval name, expected result, actual result, suspected cause, recovery step.

### What Not To Do

- Do not claim the upstream tool is installed, verified, or endorsed.
- Do not access `SKILLS_SH_API_KEY` without explicit user approval.
- Do not modify host config files without naming the exact path and providing rollback.
- Do not skip validation when importing untrusted skill content.
- Do not assume `import_skill` with default options has run validation — verify it explicitly.
