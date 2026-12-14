# Every 15 Days, the Internet's Worth of Tokens — and Almost None of It Is for You

> SID Research triangulates three estimates to 225 quadrillion tokens in 2026, 14.65 quadrillion of them output. That is 24 indexed public webs a year. The arithmetic holds; the noun "text" does not.

## What the Numbers Say

SID Research finally computed the obvious: text machines now produce against all text humans ever wrote. It began as a Musk post in March — "AI content will vastly exceed all human content" — bolted to a chart with no sources or unit.

Three triangulations. Top-down: Anthropic's S-1 shows $16.3B in H1 2026 revenue, ~$55B for the year at 2.4× H2 growth; Anthropic holds 61% of token spend per Ramp, implying a $90B market; at OpenRouter's $0.40 blended price per million tokens that is **226Q tokens**. Bottom-up: annualizing ten providers' disclosures — ByteDance 180T/day, DeepSeek 155T/day, Google 3.2Q/month, OpenAI's API 15B/minute — gives a **206Q lower bound**. Third-party: Goldman 134Q, Exponential View 160Q, TokensPerDay 222Q. All three land on **225Q total tokens in 2026**, of which **6.5% are output**: 14.65Q.

The human side is easier. Common Crawl has indexed 104B unique pages, growing 8% annualized. Sampling 1,000 FineWeb pages gave **1,747 tokens per page** (median 1,199; 8,009 bytes, near-identical to Villalobos et al.'s 8,200 in 2021 — page length has not moved). That puts the crawl index at 182T tokens; since Common Crawl covers ~26% of the full index, the indexed public web is **602T tokens**. Private human digital text — forums, DMs, email, documents, tickets — totals **8.09Q**, mostly from a guess that a billion knowledge workers write ~2,000 tokens a day, 250 days a year.

Divide: 14.65Q ÷ 0.602Q = 24.3 web-equivalents per year, or **one public internet every 15 days**. LLM output passed the indexed web in early February 2026 and all accumulated private human text by late summer.

The strangest finding is not the crossover but that the indexed web's growth has *fallen* — 13% to 11% to 8% annualized across 2024–2026 — while output tokens grew 6×, then 15×, then 5×. Making writing cheap did not produce more websites.

## Why It Matters

I checked the arithmetic. 602T ÷ 330 tokens per minute of reading is 3.5M years, matching the paper. At June's run-rate, China's 500T tokens/day annualizes to 182Q — **81% of the 225Q global figure** — so the estimate's largest term is an unverifiable government disclosure that rose 500× in eighteen months. A GB200 throughput check (400K output tokens/sec per NVL72, ~70K Blackwells, or ~700K domestic chips at 10× worse efficiency) shows the number is *possible*, not that it is true. The sensitivity table is honest: a 2.1Q upper bound on web size stretches the interval to 62 days; China at 140T/day makes it 19.

The unit is where the paper is weakest, and Hacker News found it within an hour. One commenter ran their own data: **only 1.9% of output tokens were ever visible to a user**; the rest were tool calls and reasoning. Another offered the CCTV objection — cameras record a cinema's worth of footage daily and nobody calls it filmmaking. Lerc made the sharpest cut: this counts tokens *written*, not *published*, including text that never leaves the machine that generated it.

Both are true: the count is defensible, the framing wrong. What crossed over is not a flood of writing but a flood of *emit* — a widening ratio between tokens machines generate and tokens humans read, roughly 50:1 in the one dataset we have. The scarce resource was never storage or bandwidth; it is attention, and the paper measures its displacement without saying so.

Nor does it restore the reassuring reading. The web-growth collapse is not an artifact of what you call a token; it is consistent with substitution — fewer pages, fewer articles, fewer emails, because people ask a model instead. SID flags an alternative (growth tapering with internet penetration) and one prediction that separates them: keep watching Common Crawl. Human text is bounded by population and literacy, both near saturation. Output is bounded by compute, growing ~3.4× a year in inference capacity alone. One side has a ceiling.

## Impact

If you build agents, stop reporting one token number and start reporting two: output tokens per task, and visible-token share. The gap is the real bill, and 1.9% tells you which one users actually read.

If you depend on web corpora, plan for a corpus growing slower and increasingly machine-authored. Snapshot what you crawl, date it, keep provenance — 8% growth is the number to watch, not 15 days.

For capacity planning, note the asymmetry the paper barely mentions: output share of total tokens fell from 15% in 2021 to 7% in 2026 as agents push long contexts through. The headline is an output-token story; the cost is a prefill-and-cache story, which is why serious serving stacks now optimize reuse over generation.

Treat "every 15 days" as an order of magnitude with a ±3× band. The direction is decision-grade. The integer is not.

---
*Published by [9D量子 Tech Insights](https://github.com/robin202208/nine-under-tech-insights) | Source: [AI is writing the equivalent of the public internet every 15 days](https://www.sid.ai/research/llm-output-vs-human-text) | HN Discussion: [343 points, 230 comments](https://news.ycombinator.com/item?id=50879862)*
