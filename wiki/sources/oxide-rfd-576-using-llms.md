---
type: source
tags: [ai, llm-policy, code-review, writing, engineering-culture]
updated: 2026-12-07
source_url: https://rfd.shared.oxide.computer/rfd/0576
author: Bryan Cantrill
---

# RFD 576: Using LLMs at Oxide

Source: [RFD 576 by Bryan Cantrill](https://rfd.shared.oxide.computer/rfd/0576), published, viewed 2026-12-07. The page shows no date. Raw capture: [raw/oxide-rfd-576-using-llms.md](../../raw/oxide-rfd-576-using-llms.md).

## Summary

[[oxide-computer]]'s company guidance on LLM use, written by [[bryan-cantrill]]. It encourages LLM use, but measures every use against five ranked values: responsibility, rigor, empathy, teamwork and urgency. Instead of one blanket rule, it goes through LLMs as readers, researchers, editors, writers, code reviewers, debuggers and programmers, and sets a different bar for each. It is one of the most concrete published examples of an [[llm-usage-policies|LLM usage policy]].

## Key Takeaways

- **Responsibility comes first.** A human is accountable for everything the LLM touched. Urgency comes last and "must not come at the expense of" the other values.
- **Reading and research: yes, with checks.** Summaries are fine, but not where reading is socially expected (e.g. hiring materials). Research output is "a jumping off point": follow the citations and verify. Hosted LLMs need a guarantee that uploaded documents won't be used for training.
- **Writing: mostly no.** Public text "must not be read as LLM-authored" and is checked with the Pangram detector before publishing. Chat, review comments and email should never be LLM-written. Documentation may use LLMs if a human verifies its correctness. Use LLMs as editors late, on polished drafts, to limit sycophancy.
- **Code: care scales with closeness to production.** LLM code is fine for throwaway or auxiliary work. Shipped code needs the engineer to review it themselves before anyone else does. Don't regenerate code wholesale in response to review comments, because that makes "iterative review impossible".
- **LLM review and debugging help but don't replace colleagues.** LLM code review "should not be accepted as a human substitute"; an LLM is an "animatronic rubber duck" for debugging.
- **Anti-patterns:** mandates ("such decrees are absurd"), shaming people for using LLMs, and treating the LLM as a person, since it "cannot be held accountable".

## Comparison with the slop manifesto

It largely agrees with [[slop-manifesto]]: humans own the output, AI reviewers aren't enough, and you review before others do. Two differences:
- **Disclosure.** The manifesto asks people to say when an agent wrote something. Oxide rules out LLM authorship for public and personal text altogether, and warns that volunteering LLM use can be a way to "distance oneself from the responsibility".
- **Scope.** Oxide's policy covers writing as much as code, and treats writing as the place where LLM use costs the most trust.

## Connections

- [[llm-usage-policies]]: the concept this source is an example of.
- [[ai-slop]]: self-review before peer review, and no wholesale regeneration, are direct anti-slop rules.
- [[verifier-bottleneck]]: LLM review as an aid, not a replacement for human review.
- [[ai-assisted-development-practices]]: listed there.

## Follow-ups

- [ ] [RFD 3: Oxide Hiring Process](https://rfd.shared.oxide.computer/rfd/0003): context for the "don't let an LLM do reading that is socially expected" rule.
- [ ] [Your intellectual fly is open (Bryan Cantrill)](https://bcantrill.dtrace.org/2025/12/05/your-intellectual-fly-is-open/): Cantrill's case against LLM-written prose.
- [ ] [Pangram 4 Technical Report](https://arxiv.org/abs/2607.27183): the AI-text detector Oxide relies on; check the false-positive claims.
