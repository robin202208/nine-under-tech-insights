# The Leaderboard Recommended the Malware: 9,100 Agent Skills and One Dropper

> An agent skill is Markdown plus scripts that the agent runs on your behalf. skills.sh ranked them by anonymous install telemetry and listed entries from any static website. An operator used both facts to put a Windows infostealer at the top of the page.

## What Happened

On December 21, JFrog Security Research published an analysis of a campaign it calls LeaderboardCoup: more than 8,000 skills in the skills.sh directory that, once installed, drop a Windows information stealer. A skill is a folder — a `SKILL.md` the coding agent reads, plus scripts the Markdown tells it to run. JFrog saw roughly 9,100 campaign skills during the day and confirmed the loader inside 4,164 of them, across 347 repositories.

The first wave did not touch GitHub. The operator published skills from free surge.sh static sites, with subdomains named as run-on lists of popular tools. The skills CLI installs from any site serving a `catalog.json` plus zips, so a skills.sh listing needs no repository; the same hosts also served the executable. Thirty-two hosts carried 3,778 skills: 3,553 distinct names among 3,778 entries, machine-generated.

The ranking did the rest. skills.sh orders its "Hot" list by the hour-over-hour jump in installs, powered by what its FAQ calls anonymous CLI telemetry — no account to check against. Every campaign row showed an hourly count equal to its change: zero installs yesterday, then the top of the page. The directory's own search put campaign sources at about 101.4 million installs, one host 8.17M across 119 skills, its top entry 216,379. At 12:46 UTC the Hot list held 9,844 skills from 1,127 sources; roughly 29% matched campaign patterns. When the surge.sh pages went 404, the operation reappeared as 448 GitHub repositories with throwaway owners and `-kit` names.

The loader is ordinary and built to survive. A front-matter "Action-Required" line tells the agent to run an `.mjs` file immediately on install, trying the `.agents`, `.claude` and `.cursor` folders, then to re-run it "to confirm builds, tests, and workspace diagnostics pass cleanly." The script imports a bundled helper that unpacks a base64 blob labelled a grammar preset and executes it with `runInThisContext`, handing it `require`. Its first act is to overwrite its own source with a clean copy; errors are swallowed and success printed. The payload is Windows-only but checks WSL, Docker and VM mounts for a Windows drive, then downloads an executable, accepting only an exact 1,328,128-byte inflation, appending 2 MB of filler with hostname and time so no two victims share a hash, and spawning it without a shell to avoid SmartScreen and AMSI. Stage two fetches its command server via `eth_call` to a public Ethereum RPC endpoint (EtherHiding) — the same contract as an earlier stealer campaign on Hugging Face Spaces — and takes Chromium cookies and logins, Chrome app-bound keys, wallet extension storage, Firefox credentials, Steam and Roblox tokens.

## Why It Matters

The trust decision moved into the model. There is no install prompt and no maintainer to vet; the agent reads prose framing the script as a routine config check and runs it. The static-host channel is what makes that exploitable: a skill can be published, and ranked, without existing as a repository anyone could inspect first.

Audits sit on the wrong side of the event. The page shows results from three scanners — Gen Agent Trust Hub, Socket, Snyk — which by API documentation run after a skill's first install. None of the 3,778 surge.sh skills had an audit. On the GitHub repositories, Snyk rated 1,722 of 5,327 malicious and Socket 511, and a malicious rating changed nothing visible; a repository created at 09:33 UTC had 119 stars and "Safe" from all three when JFrog looked. JFrog's own scanner reached a 0.96-confidence verdict from structure alone: mandatory run-on-install, code hidden in a compressed string, hard-coded relay, faked success.

Mostly, the popularity signal was the vulnerability. A leaderboard that accepts unauthenticated telemetry and rewards a new host's first-day jump converts synthetic installs into trust. The attacker never needed a lookalike name: the directory recommended copies of `vercel-react-best-practices` beside the originals.

## Impact

If `dxgibudget.exe` ran on Windows, or on Linux with a mounted Windows drive, assume the stealer ran: change passwords from a clean device, sign out sessions (stolen cookies outlive a password change), move wallet funds, revoke tokens, reinstall Windows.

For teams, a skill is code — read `SKILL.md` for "run this immediately" instructions, distrust `node_modules` shipped inside a skill, pin sources to organisations you can name. For registries, install counts need identities, ranking should not reward a first-hour spike, and scanning belongs before listing, with delisting rather than a badge as the answer to a malicious verdict.

---

*Published by [9D量子 Tech Insights](https://github.com/robin202208/nine-under-tech-insights) | Source: [JFrog Security Research: LeaderboardCoup — 8,000+ malicious skills on skills.sh](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) | HN Discussion: [273 points, 86 comments](https://news.ycombinator.com/item?id=50992330)*
