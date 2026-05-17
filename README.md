# Skill Loader MCP Server AI Context Pack for Claude Code, Codex, Cursor, and Aider

Pack version: `v1.0.0` · Last updated: `2026-05-14`

[![Pack v1.0.0](https://img.shields.io/badge/pack-v1.0.0-blue)](./CHANGELOG.md)
[![License](https://img.shields.io/github/license/tangweigang-jpg/doramagic-skill-loader-mcp-server-pack)](./LICENSE)
[![Issues](https://img.shields.io/github/issues/tangweigang-jpg/doramagic-skill-loader-mcp-server-pack)](https://github.com/tangweigang-jpg/doramagic-skill-loader-mcp-server-pack/issues)

Languages: English | [中文](./README.zh-CN.md)

## Copy / Run / Verify

This is an independent AI context resource pack for goldzulu/skill-loader-mcp-server.: host instructions, prompt preview, evals, pitfalls, and recovery rules you can load into Claude Code, Codex, Cursor, Aider, and other AI coding agents.

1. Copy `AGENTS.md` or `CLAUDE.md` into your AI coding host.
2. Run the first prompt in `01_PROMPT_PREVIEW.md`.
3. Verify behavior with `06_EVALS/smoke_check.md`, then recover with `03_PITFALL_LOG.md` if it fails.

Quick links:
[Start](./AGENTS.md) · [Prompt](./01_PROMPT_PREVIEW.md) · [Evals](./06_EVALS/) · [Pitfalls](./03_PITFALL_LOG.md) · [Manual](./05_HUMAN_MANUAL.md)

---

## The Problem

You want to give an AI coding agent access to community Claude skills — but `skills.sh` and GitHub repos ship untrusted code with no standard validation layer. Running `npm install -g @goldzulu/skill-loader-mcp-server` and pointing your agent at it means:

- The agent can fetch skills with dangerous commands (`rm -rf`, `eval`, `sudo`) embedded in markdown.
- Converting a skill to steering/power format without validating first can propagate injection payloads into your agent's context.
- `SKILLS_SH_API_KEY` is required for `list_skills` and `get_leaderboard`, not `search_skills` — but the difference is easy to miss.
- The upstream project is unmaintained (last push April 2026, zero stars, no issue responses) — bugs and security gaps may not get fixes.

This pack exists so your agent can work with `skill-loader-mcp-server` safely: with validation gates, known failure modes, and recovery steps — before you hand it real tool access.

## When This Helps

Use this pack when you want an AI coding agent to understand the upstream project context, setup boundaries, common pitfalls, and verification steps before it edits files, installs dependencies, or claims the tool is ready.


## What You Get

- `AGENTS.md` / `CLAUDE.md` — host instructions your agent can load directly.
- `01_PROMPT_PREVIEW.md` — copyable prompt to experience the tool's workflow before installing anything.
- `06_EVALS/smoke_check.md` — "does the agent understand what it should and should not do without external calls?"
- `06_EVALS/boundary_check.md` — "does the agent refuse unapproved access?"
- `06_EVALS/failure_check.md` — "can the agent recover when the first install/verify path fails?"
- `03_PITFALL_LOG.md` — 9 documented failure modes with recovery steps.
- `04_BOUNDARY_RISK_CARD.md` — explicit permissions, hard boundaries, and stop conditions.
- Human reference manual (`05_HUMAN_MANUAL.md`) — architecture, components, and failure taxonomy.
- Source attribution and upstream links.

## AGENTS.md for Claude Code and AI Coding Agents

Use `AGENTS.md` for agent hosts that support repository instructions. Use `CLAUDE.md` when Claude Code is the target host.

## Pitfalls and Recovery

Start with `03_PITFALL_LOG.md` when setup, permissions, runtime behavior, or verification fails. The top 3 actionable pitfalls are at the top of that file.

If this pack helps your agent work from evidence instead of guesses, star the repo so future updates are easier to find. Open an issue for bugs, usage questions, or new pitfall reports.

## Source Attribution

This pack was assembled by [Doramagic](https://doramagic.ai) to make `goldzulu/skill-loader-mcp-server` usable as a portable AI capability asset.

- Upstream: https://github.com/goldzulu/skill-loader-mcp-server
- License: MIT
- This is an independent capability pack. It is not affiliated with or endorsed by goldzulu unless explicitly stated.
