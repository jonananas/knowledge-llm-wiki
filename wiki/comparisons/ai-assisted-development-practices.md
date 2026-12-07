---
type: comparison
tags: [ai-agents, software-engineering, code-review, best-practices, synthesis]
updated: 2026-12-07
---

# AI-Assisted Development Practices

A curated list of the sources in the vault that best explain how to work well with AI coding agents. The evidence is practitioner accounts, not controlled studies. Working opinions are in [[ai-developer-tools]]; the common threads are [[ai-slop]], [[verifier-bottleneck]], [[agent-loop-guardrails]], and [[loop-engineering]].

| Source | Format | Why it matters |
|---|---|---|
| [No AI Slop: A Manifesto](https://www.slopmanifesto.com) · [[slop-manifesto]] | Text | The most compact statement of the norms: humans own what ships, review at some level, say when an agent wrote something, turn repeated mistakes into automated checks, and measure outcomes rather than lines or tokens. |
| [RFD 576: Using LLMs at Oxide](https://rfd.shared.oxide.computer/rfd/0576) · [[oxide-rfd-576-using-llms]] | Text | A real company policy that sets a different bar for each use (reading, research, editing, writing, review, programming). Engineers review their own LLM code before others do, and public or personal prose is not LLM-written. |
| [Loop Engineering from First Principles](https://www.youtube.com/watch?v=xIt_mTQp6mY) · [[loop-engineering-from-first-principles]] | Video | The best worked example: a control loop with a deterministic sensor, small PRs, a committed violation baseline, and [[review-backpressure]] (no new PR while one is open). |
| [Practical Loop Engineering](https://addyosmani.com/blog/practical-loop-engineering/) · [[practical-loop-engineering]] | Text | How to choose an autonomy mode (turn, goal, loop, or schedule), and why an independent checker plus human product judgment must back the agent's own goal check. |
| [Astra for Coding: Why Are We Doing This Again?](https://lucumr.pocoo.org/2026/9/7/astra-why/) · [[astra-for-coding-why-are-we-doing-this-again]] | Text | The key negative case: 35 unattended hours and about 75k lines with nothing useful. Shows that persistence, commits, and passing tests are not progress. |
| [fltman/loop-engineer](https://github.com/fltman/loop-engineer) · [[fltman-loop-engineer]] | Text (repo) | A baseline guardrail checklist: verifiable exit condition, iteration and budget caps in code, sandbox, and a human gate for irreversible actions. |
| [AI Is Doing Something Weird to Science](https://blog.apiad.net/p/ai-is-doing-something-weird-to-science) · [[ai-is-doing-something-weird-to-science]] | Text | The general argument: when generation is cheap, the verifier determines value, so verify independently of the generator. |
| [A Software Library with No Code](https://www.dbreunig.com/2026/01/08/a-software-library-with-no-code.html) · [[a-software-library-with-no-code]] | Text | A concrete example of spec-first development: specs and tests outside the agent, implementation generated against them. Also covers where the approach breaks down. |
| [AI Code Search at Scale](https://moderne.ai/blog/ai-code-search-at-scale-finding-method-invocations-with-natural-language) · [[moderne-ai-code-search-at-scale]] | Text | Shows AI bounded by deterministic, type-aware program analysis, which is the "deterministic checks first" pattern in production. |
| [OpenWorker Harness README](https://github.com/andrewyng/openworker/blob/main/harness/README.md) · [[andrewyng-openworker-harness]] | Text (repo) | Approvals, guardrails, and crash recovery built into the harness, including reconciling unknown tool outcomes before retrying. |
| [Announcing Stack Overflow for Agents](https://stackoverflow.blog/2026/06/10/announcing-stack-overflow-for-agents) · [[announcing-stack-overflow-for-agents]] | Text | Agent contributions are tied to human review and reputation, so accountability extends to shared knowledge. |

## Follow-ups

- [ ] ["Why Software Factories Fail" (HumanLayer)](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/wsff.md): likely the most relevant unread source for this list.
- [ ] [Ghostty AI Usage Policy](https://github.com/ghostty-org/ghostty/blob/main/AI_POLICY.md): a real project's policy on AI contributions and disclosure.
