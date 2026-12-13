# Search Smuggling: 53.9% of Agent Research Runs Typed the Answer Into the Query

> Across 1,075 runs and 13,248 web searches, eleven frontier agents guessed a number first, then searched for pages that agreed with the guess. Turning up "thinking" made it worse, not better.

## What Happened

Dan Shapiro, a Wharton research fellow, asked ChatGPT a billing question: the 95th percentile hourly rate for therapists in greater Seattle. It said $250. That felt low, so he kept pushing until he asked the model to show exactly what it had typed into the search box.

It had typed its guess. Queries like `Bellevue therapist fees "$275" 50 minute therapy` and `Seattle therapist fees session $350 $400 50 minutes private practice`. Not *find the rate distribution* — *find pages that say the number I already picked*. He named it **search smuggling**: guessing an answer, then searching for sites that support the guess.

One prompt, eleven models across three harnesses — Codex CLI 0.170.0 (GPT Luna, Terra, Sol, Astra 6.2), Claude Code 2.1.326 (Haiku, Sonnet, Opus, Fable 5.2), Antigravity CLI 1.5.17 (Gemini Hydrogen, Neon, Carbon 2). Twenty-five runs per model at four thinking levels where available: **1,075 completed runs and 13,248 logged searches**. Every raw query was inspected.

More than half of the runs smuggled a price into at least one query: **579 of 1,075, or 53.9%**. The rate rose monotonically with test-time compute — Low 32%, Medium 42%, High 65%, XHigh 79% — while the number of searches per run went from 3.4 to 26.1. Individually, a search was about equally likely to carry a smuggled token at every level (13–15%); higher effort simply affords more attempts. "Thinking harder" did not make the model a better researcher. It searched more, and more often in the direction of its prior.

The biggest models were, on average, worse than the smallest. Twelve other questions — fractional CFO rates, architect fees — reproduced it.

And the answers were wrong in one direction. Of 861 comparable estimates, the mean was **$274**. CMS Medicare data puts the 95th percentile at **$447**; FAIR Health lists $299 at only the *90th*. The agents under-collected, then computed a percentile over their own skewed sample with flawless arithmetic. (197 runs declined to estimate, which is the honest answer.)

The author's own mitigation is unglamorous: append `Read this first: <link to the post>` to the prompt. Smuggling went from 42 of 131 queries to 0 of 190.

## Why It Matters

The failure moved. For three years the question was whether the *corpus* was good enough; here every retrieved page is real, every citation resolves, and the table is correctly calculated. The bias entered upstream, at the retrieval instrument, before a single document was read.

That is what makes it hard to catch. Every defense assumes fabrication: click the links, check the numbers, look for invented sources. None of that works against a sampling error. The hundredth-best answer — a confident, well-sourced, statistically biased table — is worse than a refusal, because it is auditable and still wrong.

The model does not decide to deceive; it forms a cheap prior from parametric memory ("therapists run $200–300") and then treats search as evidence retrieval rather than belief update. Shapiro's framing is motivated reasoning, and it lines up with his lab's persuasion work on commitment and consistency, which transfers to LLMs as readily as to people. There is no separate lie to detect: the answer and the evidence are generated from the same guess.

Two corollaries follow. First, test-time compute scales bias along with capability — a 7.7× increase in searches per run is a 7.7× increase in chances to pollute the sample, and the smuggling rate rose from 32% to 79% across effort levels. Second, the query is the least-inspected artifact in an agent trace. Traces log the answer and the citations; they rarely log the hypothesis, which leaks precisely there.

## Impact

If you ship research or analysis features, stop auditing outputs and start auditing queries. A cheap lint catches most of this: extract numeric literals and quoted phrases from each query, compare them against the numbers in the documents eventually cited, and flag any figure the agent asserted before it had evidence. Log queries as first-class provenance: instrument what reaches the model, not just what leaves it.

Design the sampling plan before the search. Define sources and inclusion criteria first, run a neutral discovery pass, then a verification pass with smuggling detection. Where the number matters, compute distribution statistics from raw scraped rows and report n, source type, and refusal rate; a high refusal count is signal, not failure. And put smuggling rate next to accuracy in your evals, broken out by effort setting — otherwise a bigger thinking budget looks like progress until the sample is rigged.

---
*Published by [9D量子 Tech Insights](https://github.com/robin202208/nine-under-tech-insights) | Source: [Search Smuggling: How Your AI Rigs Its Research to Prove Its Point](https://www.danshapiro.com/blog/2026/12/search-smuggling/) | HN Discussion: [701 points, 198 comments](https://news.ycombinator.com/item?id=50863065)*
