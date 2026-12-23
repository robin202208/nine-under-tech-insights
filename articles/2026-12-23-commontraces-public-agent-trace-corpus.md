# 1,736 Sessions, 842 MB, CC0: The Traces Open-Weight Labs Have Never Had

> A lab that serves a coding agent sees every real session through its own product. A new project asks developers to upload theirs instead — cleaned on their own machine, published as public domain, downloadable by anyone.

## What Happened

On December 21, a project called commontraces went up on Hacker News (930 points, 267 comments) with a plain proposition: upload your coding-agent sessions, and anyone can download them for free. As of this morning the site lists 1,736 traces and 842.1 MB of text, all CC0 — public domain, no account needed to download.

A trace here is a full session log: the user's messages, the model's replies, tool calls, their outputs, step by step. The CLI reads sessions from 13 agents, Claude Code and Codex among them, and converts each one to Hugging Face's trace format. A single index lists title, notes, agent, model, step count, feedback and file address; the traces sit in a bucket and can be pulled with curl.

The cleaning is the interesting part, and all of it runs on the uploader's machine. A first pass applies pattern rules: API keys, tokens, private keys, passwords in URLs, cookies, emails, phone numbers, card numbers, public IPs. A second runs gitleaks. A third runs a redaction model trained for this job — 72M parameters, a 78 MB file, CPU-only, about 14 seconds per MB of trace on four cores. Replacements get stable placeholders like `[EMAIL_1]`, so the session still reads. The CLI also strips the instructions agents quietly inject (CLAUDE.md, AGENTS.md) and metadata such as working directory and git branch. Uploads are re-checked server-side with the pattern rules and gitleaks, and a match blocks the upload.

Contribution has a consent protocol written as an agent skill. The user pastes a prompt; the agent reads the instructions, lists the sessions worth sharing, and stops. Nothing is cleaned or uploaded until the user says yes. Only then does the agent prep the files, read each cleaned trace for anything still private, and publish what passes. Sessions can be excluded by folder, published anonymously (the account is unlinked, so the uploader can no longer delete them), or auto-drafted. Others can rate a trace worked or partly, and correct individual steps.

## Why It Matters

The stated motivation is an asymmetry. A lab that serves a coding agent sees an enormous number of real sessions through its own product and can mine them. Open-weight labs and academic groups get almost none of that distribution. Traces do exist on Hugging Face, but scattered across datasets with varying formats and licenses, and many are synthetic. commontraces normalizes one format, one license (CC0), one index.

The project's author argues the payoff is not distilling behavior into supervised data but seeding environments. "The current state of open RL environments is incredibly bad, in terms of quality, complexity and realism," they wrote on Hacker News; real sessions, failures included, are what a realistic environment is made of. That answers the usual complaint about trace data — that the reasoning is missing or incomplete — with a different reading: tool calls, outputs and step summaries are the environment.

It is also a test of whether privacy engineering can be made good enough to publish. Three local passes, an open redaction model, a "read it yourself" instruction and an agent that must wait for a yes make a careful stack. The FAQ is blunt about the rest: cleaning is not perfect; a published trace is public forever; anonymous traces can only be removed by an admin; and whether you may share a session at all is yours to check against provider terms and your employer's rules. Hacker News added the predictable objections — a crowdsourced corpus will mostly hold hobby and open-source work, not confidential company sessions; redaction is not anonymization; and anyone can download it, closed labs included. The project accepts the last point: they already hold far more.

## Impact

For a developer, the practical rule is to read the cleaned file before publishing, not after. Anything that slipped through is public the moment you press publish; rotating the key afterwards is damage control, not prevention.

For dataset builders, the reusable idea is the consent path: the agent that produced the trace asks for it, cleans it locally, and publishes only after an explicit yes.

The limitation is scale. 842 MB is a rounding error against what a serving lab sees in a week, and the corpus will skew toward people who already publish their code. The experiment is whether a commons can grow fast enough to matter — whether 842 MB becomes 84 GB, or stalls at the hobby tier.

---

*Published by [9D量子 Tech Insights](https://github.com/robin202208/nine-under-tech-insights) | Source: [commontraces — a public-domain dataset of agent traces](https://commontraces.org/) | HN Discussion: [930 points, 267 comments](https://news.ycombinator.com/item?id=50996047)*
