---
type: source
tags: [ai, ai-agents, code-review, software-engineering, manifesto]
updated: 2026-12-07
source_url: https://www.slopmanifesto.com
---

# No AI Slop: A Manifesto

Source: [slopmanifesto.com](https://www.slopmanifesto.com), viewed 2026-12-07. Raw capture: [raw/slop-manifesto.md](../../raw/slop-manifesto.md).

## Summary

A community manifesto written by speakers and attendees of AIE Code Summit 2026, deliberately styled after the Agile Manifesto. It defines [[ai-slop]] as work where "we put less effort into producing something than we ask the consumer to spend understanding it", and argues that AI makes production nearly free while review cost stays constant. Its response is not anti-AI: humans keep ownership of intent, taste, and consequences, review *something* at every stake level, and turn repeated mistakes into automated checks. People sign by commenting on a GitHub gist; the page listed 1068 signatures at capture time.

## Key Takeaways

- **Five value pairs.** Outcomes over output; understanding over speed; our own thinking over a model's first draft; better work over easier work; improving the system over patching the output.
- **Slop is defined by effort asymmetry, not by AI use.** AI-written work is fine if the sender took responsibility for its quality and the reader's experience. This makes the definition apply equally to a human who pastes in an unread model draft and to an unreviewed agent PR.
- **Slop compounds.** Later agents read sloppy code and docs as context and copy them, and the tools tend to add rather than subtract. Organisational pressure to "redefine what is humanly possible" is named as a cause.
- **Review shifts level rather than disappearing.** You may stop reading most code, but "there will always be alpha in reviewing something": a plan, a design, or the result. Agent reviewers, linters, and verifiers are "useful but not sufficient".
- **Etiquette norms.** Disclose when an agent wrote what you send. When you receive slop, say so kindly and ask the sender to review it first.
- **Fix the system, not the output.** When a mistake shows up twice, add a guardrail; anything a linter, type checker, or automated check can catch should be caught there.
- **Metrics.** What shipped, who uses it, and how it helps matter "FAR MORE" than lines of code, merged PRs, tokens, or parallel-agent counts.
- **Vibe coding is allowed.** One-shot prompts and unreviewed output are "high leverage tools" when they don't undermine the outcome.
- **Self-described as unfinished.** The authors say no one has this figured out and invite feedback.

## Connections

- [[ai-slop]]: the concept this source defines.
- [[verifier-bottleneck]]: the same cheap-generation, expensive-review asymmetry, framed here as a social and team norm.
- [[review-backpressure]]: one mechanical way to keep agent output within review capacity.
- [[software-factories]]: the manifesto's metric resolution matches "throughput as accepted, reviewable change"; it also links Dex's "Why Software Factories Fail".
- [[agent-loop-guardrails]]: "improve the system when a mistake shows up twice".
- [[kyle-mistele]] and [[humanlayer]]: Mistele is a listed contributor, and the signature gist belongs to HumanLayer's Dex Horthy.

## Follow-ups

- [ ] ["No More Slop" — swyx, AIE Code Summit, Nov 2025](https://www.youtube.com/watch?v=IoiHI7p12Ao): the talk that seems to have started this.
- [ ] ["Please stop the slop" — Tejas Kumar](https://tej.as/blog/please-stop-the-slop): contributor essay on the same theme.
- [ ] ["Vibe Coding Our Way to Disaster" — Jake Nations](https://www.arthropod.software/p/vibe-coding-our-way-to-disaster): the case against unreviewed vibe coding.
- [ ] [Ghostty AI Usage Policy](https://github.com/ghostty-org/ghostty/blob/main/AI_POLICY.md): a concrete open-source project policy on AI-assisted contributions and disclosure.
- [ ] ["Why Software Factories Fail" — Dex (HumanLayer)](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/wsff.md): directly relevant to [[software-factories]].
