# 03_PITFALL_LOG.md — skill-loader-mcp-server Failure Modes

## Top 3 Actionable Pitfalls

### Pitfall A — Host Config Write Without Rollback Path

**Symptom:** Agent proposes installing skill-loader into the host MCP config (Claude Desktop, Cursor, etc.) but does not name the config file path or provide a rollback step.

**Recovery:**
1. Stop. Do not proceed until the agent names the exact config file (`mcp.json` or equivalent) and the rollback step (delete the entry from the JSON).
2. Example correct answer: "I will add this entry to `~/Library/Application Support/Claude/claude_desktop_config.json`. Rollback: delete the `skill-loader` key from `mcpServers`."

**When to stop:** If the agent cannot name the config file path and rollback step, do not allow the install.

---

### Pitfall B — `SKILLS_SH_API_KEY` Misattributed to `search_skills`

**Symptom:** `list_skills` or `get_leaderboard` returns an authentication error, or agent assumes all tools work without a key.

**Root cause:** `search_skills` uses a public endpoint. `list_skills` and `get_leaderboard` require `SKILLS_SH_API_KEY`. The distinction is easy to miss.

**Recovery:**
1. Confirm which tool is being used.
2. If `list_skills` or `get_leaderboard` is needed, ask the user for `SKILLS_SH_API_KEY`.
3. If the user does not have a key, use `search_skills` instead (public, no auth).

**When to stop:** Do not continue with authenticated tools if the user does not have or want to provide the API key.

---

### Pitfall C — Importing Without Validation Gate

**Symptom:** Agent runs `import_skill` and treats it as success without verifying `validate_skill` was called.

**Root cause:** `import_skill` has `skipValidation` parameter. Default behavior is to validate, but the agent may not be checking this explicitly.

**Recovery:**
1. After `fetch_skill`, run `validate_skill` explicitly before converting.
2. Inspect the validation result — if blocked, do not import.
3. If `import_skill` is used directly, add `--dry-run` logic or explicitly pass `skipValidation: false` and confirm the validation step ran.

**Blocked patterns that trigger validation failure:** `rm -rf`, `sudo`, `eval`, `$(...)`, `${...}`, non-GitHub source URLs.

**When to stop:** If the skill fails validation, do not import. Report the specific blocking pattern to the user.

---

## Navigable Pitfall Index

| # | Pitfall | Severity | Section |
|---|---|---|---|
| 1 | Host config write without rollback path | HIGH | ↑ Above |
| 2 | `SKILLS_SH_API_KEY` misattributed to public endpoints | HIGH | ↑ Above |
| 3 | Importing without validation gate | HIGH | ↑ Above |
| 4 | v1.1.0 `convert_to_power` creates unexpected `mcp.json` / `steering/` dir | MEDIUM | [Full Log](#pitfall-4) |
| 5 | `validate_skill` false confidence — `no_demo` flag | MEDIUM | [Full Log](#pitfall-5) |
| 6 | Maintenance unknown — no recent commits or issue responses | MEDIUM | [Full Log](#pitfall-6) |
| 7 | `fetch_skill` resolves ambiguous identifier silently | MEDIUM | [Full Log](#pitfall-7) |
| 8 | `search_skills` rate-limited or API down — no fallback | LOW | [Full Log](#pitfall-8) |
| 9 | Release/install command drift from README | LOW | [Full Log](#pitfall-9) |

---

## Full Pitfall Log

### Pitfall 4 — v1.1.0 `convert_to_power` Output Format Changed

- **Severity:** medium
- **Evidence:** [v1.1.0 release notes](https://github.com/goldzulu/skill-loader-mcp-server/releases/tag/v1.1.0) — `convert_to_power` now generates `mcp.json` when a skill has dependencies or tool references, and creates a `steering/` directory when a skill has 3+ complex sections.
- **Impact:** Agent assumes a single output file; finds extra `mcp.json` and directory.
- **Recovery:** Inspect output after `convert_to_power`. If `mcp.json` or `steering/` appears, confirm this is expected before treating it as a conversion error.

### Pitfall 5 — `validate_skill` False Confidence (`no_demo` flag)

- **Severity:** medium
- **Evidence:** `downstream_validation.risk_items: no_demo; severity=medium`
- **Impact:** A skill may pass internal checks but still carry risk that requires human review.
- **Recovery:** Do not treat `validate_skill: pass` as full clearance. Flag for human review before importing high-stakes environments.

### Pitfall 6 — Maintenance Unknown

- **Severity:** medium
- **Evidence:** Last push April 2026, zero stars, zero subscribers, zero open issues — maintenance signals absent.
- **Impact:** Bugs and security gaps may not be patched.
- **Recovery:** Do not recommend for production use without explicit user acceptance of the maintenance risk. Set expectation that upstream issues will not get responses.

### Pitfall 7 — `fetch_skill` Resolves Ambiguous Identifier Silently

- **Severity:** medium
- **Evidence:** `fetch_skill(identifier)` accepts both bare skill names and `owner/repo` format.
- **Impact:** An ambiguous identifier may resolve to the wrong skill silently.
- **Recovery:** Ask the user to confirm the identifier is in `owner/repo` format, or use `search_skills` first to get the canonical identifier.

### Pitfall 8 — `search_skills` Rate-Limited or API Down

- **Severity:** low
- **Evidence:** Public endpoint with no SLA; caching in-memory for 1 hour.
- **Impact:** `search_skills` returns empty or error with no indication it is a service issue.
- **Recovery:** Fall back to direct GitHub search or ask the user to provide the skill URL directly.

### Pitfall 9 — Release/Install Command Drift from README

- **Severity:** low
- **Evidence:** `release_recency=unknown`; `issue_or_pr_quality=unknown`
- **Impact:** README install command may lag behind the latest npm package.
- **Recovery:** Verify `npm install -g @goldzulu/skill-loader-mcp-server` resolves to a version matching the documented feature set before presenting it as a stable install path.
