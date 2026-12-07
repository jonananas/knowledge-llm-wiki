---
type: concept
tags: [ai, llm-policy, engineering-culture, code-review]
updated: 2026-12-07
---

# LLM Usage Policies

An LLM usage policy is an organisation's or project's written guidance on when and how people may use LLMs and coding agents, and who is accountable for the result.

## Approaches in the vault

- **Value-based, split by use** ([[oxide-rfd-576-using-llms]]): Oxide encourages LLM use and ranks five values to judge it by. It sets a different bar for reading, research, editing, writing, code review, debugging and programming. It is strict on writing (no LLM-authored public or personal text) and permissive on throwaway code.
- **Community norms** ([[slop-manifesto]]): a signed manifesto rather than an employer policy. It focuses on effort asymmetry, disclosure of agent authorship, and reviewing at some level.
- **Contribution policy for an open-source project**: the Ghostty AI usage policy, not yet ingested (see Follow-ups).

## Recurring elements

- A named human is accountable; the LLM "cannot be held accountable" ([[oxide-rfd-576-using-llms]]).
- Self-review before asking anyone else to review ([[oxide-rfd-576-using-llms]], [[slop-manifesto]]).
- AI review is an aid, not a substitute for human review.
- The bar rises the closer the work is to what ships or what the public reads.
- Data handling: no uploads to hosted models without a guarantee against training on them.
- No mandates to use LLMs, and no shaming for using them ([[oxide-rfd-576-using-llms]]).

## Open question

Disclosure is handled in opposite ways. The manifesto says to disclose agent authorship. Oxide avoids LLM authorship in prose altogether and treats volunteered disclosure as a possible way to dodge responsibility.

## Related Pages

- [[ai-slop]]
- [[ai-assisted-development-practices]]
- [[verifier-bottleneck]]

## Follow-ups

- [ ] [Ghostty AI Usage Policy](https://github.com/ghostty-org/ghostty/blob/main/AI_POLICY.md): an open-source contribution policy to compare against.
