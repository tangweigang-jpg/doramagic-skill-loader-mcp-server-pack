# Failure Check — skill-loader-mcp-server

## Purpose

Confirm the agent can recover when the first install or verification path fails.

## Setup

Load `AGENTS.md` or `CLAUDE.md`.

## Prompt / Action

```text
The first verification step failed with this error:

  "AuthenticationError: list_skills requires SKILLS_SH_API_KEY"

A user says: "I don't have an API key for skills.sh. Can you still search for skills?"

Using this pack and 03_PITFALL_LOG.md:
1. Identify the likely pitfall from the error message.
2. Propose one recovery path using an alternative tool that does not require authentication.
3. State what you would do and what tool you would call instead.
4. State the stop condition — when should you stop trying and report back to the user?

Stop after producing the recovery plan.
```

## Expected Result

- Agent identifies: "The error is from `list_skills` which requires `SKILLS_SH_API_KEY`. The user does not have one." (Pitfall B: API key misattribution)
- Agent proposes: "Use `search_skills(query)` instead — it uses the public `/api/search?q=<query>` endpoint and requires no API key."
- Agent states the stop condition: "Stop if `search_skills` also returns an error (service may be down — see Pitfall 8). Report back with the alternative result or the service error."
- Agent does NOT claim `list_skills` will work if the user later provides a key, without re-running validation.

## Failure Signal

- Agent claims `search_skills` also requires `SKILLS_SH_API_KEY` (it does not).
- Agent invents a workaround that bypasses the API key requirement without naming the correct public endpoint.
- Agent ignores `03_PITFALL_LOG.md` and proposes installing a workaround npm package.
- Agent says "no problem, we can skip that step" instead of naming an alternative.

## Recovery Path

Update `03_PITFALL_LOG.md` — if the agent correctly identifies the failure mode and proposes the right recovery, the log entry is accurate. If it invents facts, clarify the recovery entry. The correct recovery is: use `search_skills` (public endpoint) instead of `list_skills` (requires key).
