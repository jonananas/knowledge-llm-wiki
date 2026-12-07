---
type: entity
tags: [ai-agents, developer-tools, coding-agents]
updated: 2026-12-07
---

# Claude Code

Claude Code is the host environment targeted by [[loop-engineer]]. The `fltman/loop-engineer` README says Claude Code provides loop primitives such as `claude -p`, `/loop`, `/goal`, Tasks, and cloud Routines, while Loop Engineer adds pattern selection, scaffolding, teaching, and guardrails around those primitives. [[fltman-loop-engineer]]

The [[a-software-library-with-no-code]] source also mentions Claude Code as one of the coding-agent environments capable of implementing a tightly specified library from specs and tests, using [[whenwords]] as the example artifact.

In [[practical-loop-engineering]], Addy Osmani describes `/goal` for bounded, measurable work, `/loop` for recurring local checks, and `/schedule` for cloud routines. He reports session and expiry behavior for local recurring loops as of August 2026. These details remain article-sourced and time-sensitive.

[[portal-by-spotify-claude-code-token-usage]] uses Claude Code's plugin system (hooks, scripts and skills) to enforce [[model-routing]]. A PreToolUse hook blocks large `Read` calls and redirects Claude to a skill that delegates the read to a cheaper model. The author found that CLAUDE.md rules alone were "advisory, not enforced".

## In This Vault

This page is currently based on a third-party repository and Osmani's practitioner article. It should be expanded from official Claude Code documentation before using it as a general reference on Claude Code behavior.

## Related Pages

- [[loop-engineer]]
- [[loop-engineering]]
- [[spec-driven-ai-development]]
- [[model-routing]]

## Follow-ups

- [ ] [Claude Code documentation](https://docs.anthropic.com/en/docs/claude-code) - capture the official current behavior of CLI primitives, slash commands, subagents, skills, and routines.
