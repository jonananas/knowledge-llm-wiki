# RFD 576: Using LLMs at Oxide

Source URL: https://rfd.shared.oxide.computer/rfd/0576
Author: Bryan Cantrill (Oxide Computer Company)
State: published (public). Publishing PR: https://github.com/oxidecomputer/rfd/pull/964
Date: none shown on the page. It links a Cantrill blog post dated 2025-12-05 and cites a 2026 arXiv report, so it was likely written or revised in 2026.
Captured: 2026-12-07

## Thesis

LLMs are a powerful tool, and their use is encouraged, but it must stay consistent with Oxide's values. A human stays accountable for everything an LLM helps produce. The guidance is explicitly not a static prescription.

## Values, in priority order

1. **Responsibility**, the "lodestar": "human judgement remains firmly in the loop."
2. **Rigor**: "LLMs are useful in as much as they promote and reinforce our rigor."
3. **Empathy**: consider the reader or reviewer on the other end.
4. **Teamwork**: volunteering that one used an LLM "may implicitly distance oneself from the responsibility."
5. **Urgency**: "pace must not come at the expense of our responsibility, rigor, empathy and teamwork."

## Uses of LLMs

- **As readers**: strong at comprehension and summarising. Uploading to a hosted LLM requires "assurance of data privacy" that the document won't be used for training (OpenAI's "Improve the model for everyone" toggle is given as a euphemistic example). An LLM should not stand in for reading when reading is socially expected, e.g. candidate materials in hiring (RFD 3).
- **As researchers**: useful for light research, but output is "a jumping off point", not a finished product. Use deep research, follow the citations, and verify. LLM research has made false claims about Oxide's own products.
- **As editors**: best late, once a document is already polished. Sycophancy is a risk, and it gets worse the earlier the LLM is used.
- **As writers**: the general guideline is "to generally not use LLMs to write." (Cantrill's "intellectual fly is open" post is linked.)
  - *Public writing* (blogs, press releases, social posts, public RFDs): text "must not be read as LLM-authored". Oxide checks with Pangram, which has an "extremely low" false-positive rate, and public text should report as entirely human-written before it is published.
  - *Personal writing* (chat, review comments, email): LLMs "should never be used to write" text the reader expects to be human-authored. They may inform a review comment or edit an email.
  - *Operational writing* (documentation, RFP responses): accuracy matters more than authorship, but "correctness must be verified."
- **As code reviewers**: useful when targeted, but they "should not be accepted as a human substitute."
- **As debuggers**: an "animatronic rubber duck". There is little to lose (example: debugging an I2C problem from a screenshot of a scope capture), but it should not replace working with colleagues.
- **As programmers**: good for experimental, auxiliary or throwaway code; "the closer code is to the system that we ship, the greater care" is needed. Warns against "gavage geese" dependence on piled-on complexity. The code is the engineer's responsibility. Self-review is "essential": LLM-generated code "should not be reviewed by others if the responsible engineer has not themselves reviewed it." During peer review, do not regenerate wholesale, since that makes "iterative review impossible."

## Anti-patterns

- **LLM mandates**: "Such decrees are absurd." "Executive fiats with respect to LLM usage will not be forthcoming."
- **LLM shaming**: compared to dietary choices; "decidedly anti-social to interrupt someone's meal to register disapproval."
- **Anthropomorphisation**: "an LLM is (emphatically!) not a person" and cannot be held accountable. No persona prompts. Cites the Shell Game podcast, season 2.

## Mechanics

Points to an internal "LLMs at Oxide" document (https://github.com/oxidecomputer/meta/tree/master/engineering/llms; not public).

## Determinations

"LLM use is encouraged at Oxide", provided it stays consistent with "our responsibility to our product, our responsibility to our customers — and our responsibility to one another."

## References

- RFD 3, Oxide Hiring Process: https://rfd.shared.oxide.computer/rfd/0003
- Pangram 4 Technical Report (arXiv:2607.27183): https://arxiv.org/abs/2607.27183
- Shell Game, Season 2: https://www.shellgame.co
- Bryan Cantrill, "Your intellectual fly is open": https://bcantrill.dtrace.org/2025/12/05/your-intellectual-fly-is-open/
- Rubber duck debugging: https://en.wikipedia.org/wiki/Rubber_duck_debugging
