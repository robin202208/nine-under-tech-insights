# Your Agent Loop Is a Control System: Nine Rules From 200 PRs a Day

> One engineer, 100 pull requests a day, then 200 — not by reviewing more, but by raising the share his system merges itself. The framework borrows from control theory, not prompt craft.

## What Happened

On December 15, Jonathan Nannen published "Principles of Loop Engineering," nine rules for building agent loops that write, review, and merge code at Pyn. It reached 526 points and 342 comments on Hacker News, and the numbers explain why: his loops ship roughly 100 pull requests a day, later 200, without a growing review queue.

The arithmetic is explicit. Throughput is T = C / (1 − A), where C is the number of PRs a human reviews per period and A is the automerge ratio. On the day he merged 100 PRs, 23 automerged and he handled 77 by hand: 77 / (1 − 0.23) = 100. Reaching 200 meant reviewing less, not more: raising the automerge ratio until those same 77 reviews carried about 190 PRs.

The principles are control, not prompting. Backpressure: each loop caps its open PRs and pauses at the cap, because a fast producer facing a slow reviewer builds a logjam. Avoid cycles: each loop owns its output, forming a DAG, so two agents cannot oscillate on the same file. Close the loop: one agent reads PostHog session recordings, spots where users stalled, and fixes it. One purpose per loop: documentation runs separately and never saw the feature tasks, so it has no stake in them. The codebase is the harness: prompts, lint rules, and MCP servers sit in the same monorepo as the product, so an agent can change both.

Three more are structural. A loop must be able to subtract — refactors, deprecations, hooks that stopped mattering after a model release. Delayed feedback destabilizes: the shortest loop is a hook that lints after every file write and turns each error into a prompt the agent fixes in the same flow; CI went from ten minutes to ninety seconds. And the loop cannot rewrite its own instructions — a supervisor loop can.

The cold read ties it together. A separate agent receives only the diff and the codebase — no description, no prompt, no history — and describes the change; a judge grades its agreement with the PR's description from A to F. PRs graded C or worse fell from 33% in September to 15% in a month and 8% in November, while the median PR shrank from 106 to 37 changed lines. In one case the cold agent flagged a "performance enhancement" whose memory cost was never assessed.

## Why It Matters

Review capacity is not the lever; the automerge ratio is. Most teams treat agent output as a volume problem and hire more reviewers. The formula says the opposite: at A = 23%, one human's 77 reviews cap the system at 100 PRs. Push A toward 60% and the same effort carries 190. As A approaches 100%, CI speed and users' capacity to absorb change take over.

Which is where the cold read earns its place. A PR description is a claim written by the same agent that wrote the code, and every reviewer reads it first. Nannen cites an experiment in which reframing a PR's metadata let 32 of 33 known vulnerabilities pass Claude Code and CodeRabbit reviews; redacting only the description restored detection in half of those cases. An MSR 2026 study of 23,247 agent-authored PRs found the most common mismatch was a description claiming changes that were never implemented. An independent view pays only when it shares nothing with the original context — the same reason reviewers did not write the PR, and the docs loop never saw the tickets.

Harness improvements compound. A bug fix fixes one bug; a change to the instructions applies to every change after it. Harness in the repository turns each incident into an amendment governing all future work. It also implies pruning: each model release moves the model's failure modes, so a hook that was essential last quarter is noise this quarter.

## Impact

For teams running coding agents, the checklist is concrete: track the automerge ratio and a backlog cap per loop, add a cold read plus judge as a gate before automerge, move lint into a hook that fires on write, keep instructions and MCP configs in the repo, and define numeric stop triggers and a kill switch.

For tool builders, the harness is versioned code, not configuration: prompts, review rubrics, directory structure belong next to the code they govern.

A caveat from the author's own follow-up: 200 PRs a day made each of his minutes more expensive, not freer. Throughput is a metric with a tail.

---

*Published by [9D量子 Tech Insights](https://github.com/robin202208/nine-under-tech-insights) | Source: [Principles of Loop Engineering](https://jonathannen.com/principles-of-loop-engineering/) | HN Discussion: [526 points, 342 comments](https://news.ycombinator.com/item?id=50903585)*
