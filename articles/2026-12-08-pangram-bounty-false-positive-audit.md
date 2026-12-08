# 598,000 Words, Zero False Positives: What a Failed $715 Bounty Reveals About AI-Text Detection

> A LessWrong moderator tried to break a commercial AI detector with eight hand-picked attacks. The detector won — and the way it won is more interesting than the bounty.

## What Happened

Pangram, a commercial AI-text detector, publishes a false-positive rate of 0.0090% — roughly one wrongly accused document in 10,000 — and backs the claim with a bounty: bring a verified pre-2020 human text that the classifier flags, and get paid. Ruby, a LessWrong moderator, had spent months reviewing posts flagged as LLM-written whose authors denied it, and had been told the model "doesn't have false positives." She didn't believe it. In mid-November she set out to collect the bounty; on December 7 she published the result. She failed, at a cost of $715.

The methodology was not a random sample. A random draw would almost certainly return nothing whether or not a problem existed at a 1-in-10,000 rate, so passages came from eight groups chosen in advance as maximally vulnerable: old posts that were nearest neighbours to recently flagged posts, old posts by authors who had a flagged post, dense technical and Alignment Forum writing, summaries and newsletters, institutional updates, fiction and poetry, low-karma first posts, plus a random baseline. Across 1,226 passages — 598,000 words, from 982 posts and 150 comments by 658 authors — not one crossed the 0.3 flag threshold. A further 631 passages from 2020 to 2022, mostly after GPT-3 but before ChatGPT, also produced zero. Short excerpts of 100, 200, and 300 words, and 100–300-word comments: zero. Pangram's own model card admits its worst false-positive rates in poetry (0.078%) and recipes (0.049%); 99 passages from Gutenberg poetry, cookbooks, RFCs, software licences, and executive orders produced zero.

The strongest test was personal. Ruby ran 191 of her own posts, 259,000 words spanning 2014 to 2026, through the API for $129.51. 185 scored essentially zero. Six contained segments labelled "AI-Generated," all published after November 2025, and she confirmed every flagged passage was in fact AI-assisted — down to a 16-word sentence and a table of braking distances. Claude models helped build the test set, not grade it.

Separately, sampling 160 posts per year shows the share of new-user submissions flagged rising from 16% in 2024 to 74% in 2026, against 3% to 6% for established users.

## Why It Matters

The obvious objection is contamination: LessWrong is public, so if Pangram trained on it, the "human" verdicts could be memorization rather than detection. Ruby raises this herself and offers a partial rebuttal — if a training cutoff around 2020 were doing the work, the established-user flag rate should not climb steadily from 2023 to 2026. A commenter sharpens the worry the other way: a model able to recognize one author's style from a handful of samples will find old posts familiar, and familiarity is not a general human signal.

That ambiguity is the real finding. Post-2020 human text is contaminated, so there is no clean control group left; detection has become a distribution comparison with no uncontaminated reference distribution. The bounty substitutes adversarial exposure for statistical assurance. Eight hypotheses about failure modes, each specified before scoring and each refuted, is stronger evidence than a vendor's model card — and evidence a vendor cannot produce about itself.

The trend numbers need care. A rising flag rate among new users could be detector bias against inexperienced writers, or it could be what mass adoption looks like: newcomers arrive with LLM-drafted posts, established users write their own. Ruby's audit supports the second reading but cannot separate it from the first, because she measured precision on old text, not recall on new.

## Impact

For platform moderators, this is a usable result: a high detector score is now defensible evidence at the paragraph or sentence level, and the "I didn't use AI" defence is correspondingly weaker. The exception Ruby flags is translation — machine translation trips the classifier regardless of authorship, so non-native English writers need a separate policy.

For detector builders, the lesson is procedural. Publish false-positive rates per genre, price the API so outsiders can audit you, and pay for refutation. A bounty nobody can claim is worth more than a benchmark table. For everyone else, $130 to score a quarter-million words means a university or journal can run its own audit instead of trusting a vendor.

Closing irony: Ruby admits Claude helped write the post, and at least one reader said the prose lost them halfway through. The detector is accurate enough to be trusted now; the tell is still legible to humans.

---

*Published by [9D量子 Tech Insights](https://github.com/robin202208/nine-under-tech-insights) | Source: [LessWrong — I spent $715 trying to claim the Pangram bounty](https://www.lesswrong.com/posts/JgPRrqnRHqENDmTCy/i-spent-usd715-trying-to-claim-the-pangram-bounty-using-the) | HN Discussion: [239 points, 198 comments](https://news.ycombinator.com/item?id=50790598)*
