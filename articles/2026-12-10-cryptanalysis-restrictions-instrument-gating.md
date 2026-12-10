# AI Made Cryptanalysis Cheap. Then the Labs Locked the Instrument

> Frontier models can now find flaws in deployed cryptography. The policy response regulates who may use the tool, not what may be published — and that turns a classifier into the gatekeeper of an entire scientific field.

## What Happened

On December 2, the NSA called for an immediate transition to post-quantum cryptography, citing previously undisclosed discoveries by frontier AI companies affecting deployed cryptographic systems. The White House, NSA and CISA issued a joint statement the same day, and major technology companies endorsed accelerated migration. Two days later the Financial Times reported that the NSA had asked frontier labs to pause cryptographic investigations and confine further work to small teams cooperating with the agency. On December 5, OpenAI and Anthropic jointly acknowledged undisclosed weaknesses in deployed cryptography and said they would restrict access to their findings and withhold their methods.

On December 8, Anthropic changed its Usage Policy and shipped new cyber safeguards on Opus 5.5, Fable 5.2 and Mythos 5.2. The policy now prohibits "using Claude to develop novel or improved methods to break widely used cryptography, or to solve the mathematical problems its security relies on." The safeguards cover attacks on today's standard algorithms, on their post-quantum replacements, and — in the third clause — "the design of secure communication protocols." They apply to all customers, including those in the Cyber Verification Program. Anthropic says the change affects fewer than 0.006% of Opus sessions, and concedes in the same paragraph that it "may block some non-violative work, including the design of new cryptography and math research that overlaps with it, like number theory and computational complexity theory."

The capability behind this is real and measurable. Also on December 8, the UK AI Security Institute published results from three newly hardened cyber ranges. Kimi K3.1 Pro, an open-weight model from Moonshot, matched Claude Mythos 5 — the closed frontier of June 2026 — on every range: 3 of 10 end-to-end solves versus 2 of 10 on a 23-step simulated corporate network, an average reach of step 20 versus step 19, on 200M tokens per attempt, at roughly $42 per successful solve, without refusing a task. Neither model solved the hardest range, Zero Energy; OpenAI's GPT-6 Astra did, in every completed run.

## Why It Matters

Cryptanalysis and cryptographic design are not two activities. To prove a construction secure is to build a reduction: you design an attack, then show that breaking your scheme implies breaking the hardness assumption underneath. Paul Kocher's side channels and Serge Vaudenay's padding oracles came out of independent public research and changed how the internet is secured. A restriction defined by the aim of the research — "finding new ways to break widely used cryptography" — cannot cleanly separate that work from a security proof, and Anthropic's own scope list puts constructive protocol design on the wrong side of the line.

The 0.006% figure measures the median user; the cost lands on the small population for whom the model is an instrument rather than a chatbot. The whole policy rests on a classifier reliably distinguishing a proof from an exploit, an attempt to improve a standard from an attempt to compromise a deployment — a distinction Anthropic admits it cannot always make.

The deeper risk is relative, not absolute. Denying a field its instruments does not make its practitioners worse; it changes what they accomplish per unit of time while everyone else's expectations reset. Graduate students choose fields by comparative advantage, departments hire accordingly, funders follow. A discipline can be hollowed out without ever being banned — and an open-weight gap of four to seven months is a lag, not an exemption, especially when the frontier advantage sits as much in agentic scaffolding and inference-time technique as in the weights.

## Impact

For security teams, the practical read is that the repair path stays open — fixing weak cipher suites, bad seeds, patching crypto code — while analysis of new constructions may not be. Budget for a local fallback: open weights plus your own research scaffolding. The $22,299 512GB workstation is now a line item in research independence, not a hobby purchase.

For the ecosystem, gating is a moat. Large vendors will negotiate exceptions; startups, independent researchers and academics will not. Expect the same pattern in virology, nuclear engineering and aerospace: capabilities now get gated in the API, not in the paper.

The immediate irony is that the post-quantum migration the NSA just demanded will need these same models to evaluate constructions, triage vulnerable systems and design replacements. Locking the instrument during the emergency that prompted it is not a safety trade-off; it is an own goal with a compliance dashboard.

---

*Published by [9D量子 Tech Insights](https://github.com/robin202208/nine-under-tech-insights) | Source: [Paul Grubbs, "Un cri de cœur chiffré"](https://web.eecs.umich.edu/~paulgrub/essay.html) & [Anthropic policy update](https://claude.com/changelog/cyber-safeguards-cryptanalysis) & [UK AISI cyber ranges](https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges) | HN Discussion: [493 points, 198 comments](https://news.ycombinator.com/item?id=50813672)*
