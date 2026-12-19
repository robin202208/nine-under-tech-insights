# Rattle: Anthropic Verified a Rust-Like Compiler Down to the x86 Bytes — and Published Its Trusted Base

> A Rust-like dependently-typed language whose proofs follow contracts from source to MIR to the executable — and whose most honest artifact is the list of things it still asks you to trust.

## What Happened

On December 18, Anthropic published Rattle as an Apache-2.0 research preview in a single repository with three artifacts: the Rattle language and compiler, AnTT — a dependently-typed proof assistant that hosts contracts and proofs — and a formal model of x86 processors and Linux processes, written in both Lean and AnTT. Within a day the repo passed 9,100 stars and 573 points on Hacker News.

Mechanically, functions carry `requires`/`ensures` contracts written in AnTT. The compiler lifts them into proof obligations over MIR, an intermediate representation with fully defined formal semantics; a verified backend then carries those theorems down to the emitted x86-64 Linux binary. The compiler is self-hosted and bootstraps from AnTT: the build rebuilds itself four times and requires the last two O3 builds to match byte for byte.

A verified zlib decompresses whole files about 1.5× faster than libdeflate in preliminary benchmarks. A verified ray tracer is proved from the rendering equation over real numbers down to floats, SIMD and threads. AnTT has checked nearly all of Lean's Mathlib — over 230,000 theorems — plus Levent Alpöge's LLM-assisted proof of the Generalized Riemann Hypothesis, translated into 1.4 GB of proof terms. The x86 model boots Linux to a shell on four processors, runs GCC, Python, Java's JIT, nginx and Doom — and runs Lean checking a proof about the model while running on the model.

The same day, Modestas Valauskas published three reproducible bugs in the verified parser: an attribute hint before a char literal breaks a `match`, a supertrait named `spec` breaks a trait declaration, and a target clause after `impl Copy` is misread as a higher-ranked bound.

## Why It Matters

Anthropic's stated motivation is the agent era: "formal verification of programs is a critical technology for enabling the correct and secure development of software when LLMs write most code." The repository ships Agent Skills so a model can be handed the language, and the design is meant to scale "with increasing model intelligence." The bet is that proof mechanization was the scarce input and models make it cheap — a different theory of safety from benchmark gating: don't review the code, check a machine-verifiable certificate.

But the release's most valuable page is its threat model, which reads as a list of what "verified" does not mean. The borrow checker and proof generator are untrusted because AnTT checks their output. Trusted instead: AnTT's kernel and elaborator ("no person has read the kernel line by line"), the front end, the definitions, the machine model (tested, not proved, to match real silicon, and known to miss rare executions), the driver, the `rattle` executable itself, and Bazel. Listed holes include stale proof caches — Anthropic says it used one to verify a false contract — and misleading contracts, where `Some LIMIT` binds a new variable and matches any `Some`. Worse, the front end "silently miscompiles some programs," so a proof describes the MIR that was produced, not the source you read. An AI-agent audit attacked nearly all of it and found no miscompilation in the verified backend, but dozens of bugs in the front end, foreign-function support and contracts.

The parser bugs make the same point. The parser provably agrees with its specification; the specification is an executable grammar, and it says something slightly different from what its authors meant. Verification does not delete trust. It relocates trust into specifications and a small base — which is progress, because assumptions can be reviewed while "it's correct" cannot.

## Impact

For compiler and formal-methods teams this is a scale milestone: end-to-end verification is no longer only a result about a subset language, but a toolchain that ships zlib, a ray tracer and a self-hosted O3 backend. The boundaries are explicit — x86-64 Linux only, a four-to-six-hour bootstrap on 32 GiB of RAM, no package registry, no timing or side-channel guarantees, and abort-freedom still open for stack overflow.

For teams writing high-assurance code, adoption is incremental: Rattle accepts a Rust dialect without contracts and still yields memory-safety proofs, so the entry point is "Rust that gets checked," not a rewrite.

For people building agents, expect "verified" to become a marketing word; the differentiator will be the threat model — which base is trusted, what was tested rather than proved, and whether the specs are legible to the humans who must sign them. Rattle publishes its list. The three parser bugs are the reminder that the list is where the work now lives.

---

*Published by [9D量子 Tech Insights](https://github.com/robin202208/nine-under-tech-insights) | Source: [Anthropic's Rattle (GitHub)](https://github.com/anthropics/rattle) & [Three bugs in Anthropic's verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/) | HN Discussion: [573 points, 356 comments](https://news.ycombinator.com/item?id=50953345)*
