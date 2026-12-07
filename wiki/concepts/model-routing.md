---
type: concept
tags: [ai-agents, token-cost, llm, developer-tools]
updated: 2026-12-07
---

# Model Routing

Model routing sends each kind of agent work to the cheapest model that can do it well. An expensive frontier model keeps the reasoning, planning and editing. High-volume, low-judgment work such as reading large files, summarising, or generating boilerplate goes to a cheaper worker model. Only the worker's compact result returns to the main model's context.

## Example

[[portal-by-spotify-claude-code-token-usage]] routes [[claude-code]] file reads above a line threshold to a Gemini 2.5 Flash "bulk-reader" running on [[portal-by-spotify]]. It reports roughly 90% mean token savings on bulk reads in one Java monorepo. The evidence is thin; see the source page.

## Design points

- **Enforce, don't advise.** Rules in a prompt or CLAUDE.md get ignored. Intercepting tool calls with a hook, so that a large `Read` is blocked and redirected, makes routing reliable.
- **Route by cost and risk.** Delegate I/O. Keep editing (which needs exact line numbers) and reasoning (debugging, architecture, safety-critical code) on the strong model.
- **Thresholds matter.** Each delegation adds latency (10–30 s in the Spotify example), so small reads are cheaper to do directly.
- **Cheap workers still need checking.** A summary can silently drop the one detail that matters; in the Spotify case it missed a thread-safety bug. See [[verifier-bottleneck]].

## Related Pages

- [[agent-harnesses]]
- [[local-agent-inference]]: another way to cut cost, running models locally rather than routing between hosted ones.
- [[claude-code]]
