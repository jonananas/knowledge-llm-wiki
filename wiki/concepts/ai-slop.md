---
type: concept
tags: [ai, code-review, software-engineering, ai-agents]
updated: 2026-12-07
---

# AI Slop

AI slop is low-effort output, usually model-generated, that is passed along without the sender taking responsibility for its quality or for the reader's experience. [[slop-manifesto]] gives a working definition: "Slop is when we put less effort into producing something than we ask the consumer to spend understanding it."

## Characteristics

- **Effort asymmetry.** A thousand-line PR or a ten-page document now costs close to nothing to produce, but reviewing it costs as much as it always did. This is the team-level version of the [[verifier-bottleneck]].
- **Not the same as "AI-written".** Using AI does not make something slop. Passing it on unreviewed and unowned does.
- **It compounds.** Agents read existing code and docs as context and copy what they find, so slop in a repository breeds more slop. Tools that lean toward adding rather than removing make this worse.
- **It is driven by pressure.** The manifesto names organisational pressure for throughput as a main cause, along with working around problems instead of solving them.

## Countermeasures

From [[slop-manifesto]]:

- Own the intent, taste, and consequences of what you ship; do your own thinking before handing work to a model.
- Disclose agent authorship and check the parts that matter before sending.
- Review at some level for every change: code, or at least the plan, design, or result. Automated reviewers are useful but not sufficient.
- When a mistake repeats, encode a check (linter, type checker, CI) instead of patching outputs. See [[agent-loop-guardrails]].
- Measure outcomes (what shipped, who uses it) rather than lines, PRs, or tokens. See [[software-factories]].
- Limit generation to review capacity, e.g. with [[review-backpressure]].

[[oxide-rfd-576-using-llms]] turns several of these into company rules: the responsible engineer must review LLM-generated code before anyone else does. Code should not be regenerated wholesale in response to review comments, because that makes "iterative review impossible". Public and personal writing should not be LLM-authored at all.

## Related Pages

- [[llm-usage-policies]]

- [[verifier-bottleneck]]
- [[review-backpressure]]
- [[software-factories]]
- [[agent-loop-guardrails]]
- [[loop-engineering]]
