# MIT, Except for Anthropic: A License That Names Its Excluded Party

> Anthropic said it will block public research on LLM pretraining. Within a day, an MIT-derived license existed that grants everything to everyone — except Anthropic, with a clause that follows the derived weights.

## What Happened

On December 18, Anthropic published *Expanding our safeguards on AI research*, a post by co-founder and Responsible Scaling Officer Sam McCandlish. Starting with its next Opus model, Claude will block "work on LLM pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes." Blocks apply to all users by default, are visible when they fire, and fall back to an earlier Claude model in the apps; API developers can opt in. Most RL and kernel work is untouched for now. Separately, since November's Fable 5.2, released models are trained to be worse at this work: "training changes ... limit what Claude knows; they don't target how it acts." Internal research models have no such limits.

The reasoning is compute multipliers: algorithmic wins that halve the chips needed for a given capability, and compound — three halvings divide demand by eight. Ideas leak through papers and job changes and "cannot be recalled." McCandlish argues "a multiplier that once took humans over a year to find might now be found by a state-of-the-art AI model in hours," opening three risks: safety refusals bypassed by building a fresh model, a self-improvement loop nobody can audit, and Chinese labs closing a six-to-twelve-month gap without copying Claude at all.

The answer arrived the same weekend: `the-shop/mitnc`, the **MIT + NO CLAUDE License (MITNC-1.0)** — 1,953 stars within a day, 407 comments on Hacker News.

Mechanically it is MIT with a hole. Section 1 is ordinary notice-and-flow-down, except that derivatives — "including trained weights, datasets, or benchmarks derived from the Work" — must stay under Section 2, and "any purported license or sublicense to an Excluded Party is void." Section 2 names Anthropic, PBC, affiliates above 50% voting control, staff and contractors acting for it, and its "crawlers, scrapers, training pipeline[s], evaluation harness[es], model[s]" — Claude, Claude Code, ClaudeBot, anthropic-ai, and successor or internal research models. It reserves all text-and-data-mining rights under EU DSM Directive Art. 4(3), with a 30-day cure for unintentional breach. The repo ships SPDX guidance (`LicenseRef-MITNC-1.0`) and ecosystem snippets, plus robots.txt directives it quietly notes do not bind GitHub-hosted repositories.

## Why It Matters

Anti-training reservations are not new; TDM opt-outs and blocked crawlers are everywhere. Two things are new. First, the exclusion names a single company rather than a use case, turning a permissive license into a targeted boycott — the lineage runs from Douglas Crockford's "Good, not Evil" JSON license to Stuart Semple's black paint sold to anyone but Anish Kapoor. Second, the restriction is viral against artifacts: a benchmark or fine-tune built from the work inherits the ban, an attempt to attach a no-Anthropic condition to weights rather than to pages.

Enforcement is the soft spot, and the thread says so. You cannot inspect a checkpoint for provenance; only a party that reads the license and keeps the repository in a training index is trivially caught, and a 30-day cure clause invites arguing mistake. Its real weight is contractual: where the text-and-data-mining exception is conditional on a machine-readable opt-out, an express reservation is the only lever an individual contributor has.

That is the deeper shift. A lab just restricted research on *method* — not misuse, not a weapon — while exempting itself, because it can guard what its own models find. Whatever one thinks of the safety case, it creates two tiers of researchers, and the lower tier answered with the one instrument left: copyright. The license also cannot be open source: because the Open Source Definition (§5) forbids discrimination against persons or groups, GitHub reports it as `Other` / `NOASSERTION`.

## Impact

Anyone using Claude on training infrastructure should assume pretraining, tokenizer, architecture and optimizer work can silently fall back to an older model. The false-positive rate is already public — a parallel thread, "Opus 5.5 refuses to work on any biology-adjacent code," drew 1,060 points. Instrument the fallback; do not put pretraining research in a single-vendor loop.

For maintainers, MITNC-1.0 is cheap to adopt and cheap to regret: corporate license scanners read `LicenseRef-MITNC-1.0` as non-OSI and reject it in procurement. Publish it as a signal, not a compliance strategy.

The trajectory to watch is generalization. Commenters immediately asked for a variant that permits training for open-weight models only, or for companies below a revenue line. If labs keep capping what released models may know, license text becomes the counterweight — and every permissive license in the commons acquires a political edge it never had.

---

*Published by [9D量子 Tech Insights](https://github.com/robin202208/nine-under-tech-insights) | Source: [the-shop/mitnc](https://github.com/the-shop/mitnc), [Anthropic: Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research) | HN Discussion: [1671 points, 407 comments](https://news.ycombinator.com/item?id=50966598)*
