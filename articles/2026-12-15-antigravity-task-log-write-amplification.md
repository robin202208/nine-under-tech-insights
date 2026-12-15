# 287 GB to Maintain a 25 MB Log: Antigravity CLI's Quadratic Write Bug

> One orphaned background task, one 25 MB text file, 287 GB of disk writes in 3.5 hours. A month and five platform reproductions later, the fix is still an open flag.

## What Happened

On November 18, FaridSafi filed issue #1641 against `google-antigravity/antigravity-cli` (1.5.11, Linux x86_64). A `run_command` step went to the background — a test runner that redrew its status block once a second — and never exited. The model turn ended a minute later, so nothing cancelled or read the task. It stayed orphaned.

From then on, the `agy` process truncated and rewrote the task's entire output file every second. The file grew at ~1 KB/s to 25 MB. Sampling its size every 5 ms showed it fall to 0 and climb back in 1 MB steps — seven times in six seconds. `/proc/<pid>/io` recorded 252 MB of writes in 10 s; 287 GB total.

Commenters disassembled 1.5.30 and the 2.40.0 desktop `language_server` and found the cause. A 1-second ticker in `waitInBackground` passes the full accumulated output to `LogProgress(ctx, fullOutput, true)` on every tick. `LogProgress` calls `WriteFile` — `O_WRONLY|O_CREATE|O_TRUNC` — in both branches; even the non-overwrite branch reads the file into memory, appends, and writes it all back. An `AppendFile` helper already exists in the same package. Because each tick truncates to zero and closes the descriptor, ext4's `auto_da_alloc` and btrfs flush-on-close push the full rewrite to the device without any `fsync`.

A sibling issue, #1486, adds SQLite write amplification: 32 KiB pages with `synchronous=FULL`, committed every 150 ms by a streaming debounce. A 3.6 MB conversation produced 130.8 MB of WAL in ten minutes; six parallel runs wrote 451 MB in twenty. Reproductions now span macOS arm64, Windows 11, Fedora, Linux x86, and Termux aarch64. The measured ratios depend on the trickle: 350 KB of new output cost 8.6 MB of physical writes on macOS (24.5×), and 40 bytes cost 2.78 MB (~70,000×) in a 205 KB log on Termux. A 22-hour session with a 35 MB conversation database and 40 MB of task logs accumulated 36 GB (~900×); active sessions exceed 125 GB/day. Output is also stored twice, copied once more to `steps/N/output.txt`. As of 1.5.30 — a month later — it is still open, with no flag to cap or disable task-log persistence.

## Why It Matters

The arithmetic is the story. Each rewrite costs the current log size, so a command that runs for T seconds writing r bytes per second produces roughly ½·r·T² bytes of writes. Linear output, quadratic I/O. At 1 KB/s a dev server writes ~6.5 GB in its first hour and ~400 GB over eight. The same pattern appeared in OpenAI's Codex: issue 28224 reported 37 TB written in 21 days (~640 TB/year), closed after three PRs removed 85% of the logging.

What makes this class of bug hard to see is that capacity monitors can't catch it. The 25 MB file stays 25 MB. `df` is flat. The cost lands on endurance — finite program/erase cycles on NAND — where one commenter's 1 TB Apple SSD already reported 79.17 TB written in 558 power-on hours. The metric that catches it is `write_bytes` or SMART, not free space.

The deeper issue is architectural: an agent harness is now a storage system with an LLM in front of it. Transcripts mirrored across four JSONL structures, a conversation database, FTS5 summaries, and task logs all persist on independent timers, decoupled from what actually changed. Every UI progress tick became a persistence tick. And the orphaned task exposes a lifecycle question separate from persistence: the turn ended, nobody would read the output, and the task kept running until someone noticed the disk counters.

## Impact

If you run any AI coding CLI, measure it: `/proc/<pid>/io` on Linux, `proc_pid_rusage` on macOS, Resource Monitor write bytes on Windows, plus SSD SMART host writes. Laptops and mobile flash are the worst place for this. A community mitigation toolkit (`antigravity-ssd-shield`) and PR #2570 exist; there is no official cap yet.

For harness builders, the fix is structural, not cosmetic: append-only delta writes with `O_APPEND`, per-task log size limits or ring buffers, `synchronous=NORMAL` for re-renderable UI state, and debouncing persistence rather than just repainting. Add "bytes written per task" to CI with a synthetic trickle that runs for hours — unit tests never reach the quadratic regime. Above all, treat unread logs as a budget item: if nobody is going to read it, don't write it.

For evaluators, disk endurance belongs next to tokens and dollars in harness comparisons. The same model behind a different harness can cost different hardware.

---

*Published by [9D量子 Tech Insights](https://github.com/robin202208/nine-under-tech-insights) | Source: [Antigravity CLI issue #1641](https://github.com/google-antigravity/antigravity-cli/issues/1641) | HN Discussion: [490 points, 205 comments](https://news.ycombinator.com/item?id=50888073)*
