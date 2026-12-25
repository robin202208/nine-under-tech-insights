# 1.45 Bits per Weight: A 26B Looped Reasoner Fits in 4.8 GB

> Fermion Research compressed Thinking Machines' Inkling-2-Mini 11×, from 52.1 GB of 16-bit weights down to a 4.80 GB file, and kept 98.8% of its benchmark scores. The part nobody outside the company can inspect is how.

## What Happened

Fermion Research released Neutrino-2 this week: a 26.4-billion-parameter reasoning model whose canonical weight file is 4,795,427,584 bytes — roughly 1.45 bits per parameter. That is 10.87× smaller than 16-bit weights (52.14 GB) and 4.07× smaller than the 19.53 GB official release of its base model, Inkling-2-Mini, from Thinking Machines Lab.

Inkling-2-Mini is a looped mixture-of-experts model: 26.4B total parameters, about 5.4B active per token counting the loop, because the model passes through its looped layers three times. That is precisely why sub-2-bit compression is hard here. A repeated block re-reads its own quantized output on every pass, so an error in the looped core compounds token after token. Community builds fall back to 4-bit and 8-bit for large parts of the network, stall between 7 GB and 9 GB, and still lose accuracy.

Neutrino-2 was run against the official release on nine benchmarks, 11,689 prompts, identical scoring: 86.97% average versus 88.01%, or 98.8% retained. It ties MATH-500 (98.40%) and beats the official release on HumanEval+ (93.29 vs 92.68), BFCL (78.06 vs 76.13) and 11-language MGSM (89.78 vs 89.38). The losses sit in GPQA-Diamond (78.79 vs 85.61) and strict IFEval (89.65 vs 92.98), with MMLU-Pro at 82.20 vs 84.05. Fermion reports zero repetition loops in 11,689 prompts; the base model card warns about long reasoning loops.

Speed comes from fused Metal 4, ARM64 NEON and CUDA kernels that read the packed weights directly into GPU registers and SIMD lanes, never expanding them to 16 bits, plus a 131 MB speculative draft head that verifies up to 16 tokens in parallel. Result: 102.1 tok/s sustained on a fanless 16 GB M5 MacBook Air, 44.4 tok/s without the head, 17.3 tok/s on CPU cores alone, and 2,073 tok/s on one H100. Fermion-KV holds a 131,072-token context in 6.3 GB of total RAM — a 0.85 GB cache, 6/6 needle retrieval, 1.85× faster prefill than FP16.

## Why It Matters

Two constraints have kept frontier-class reasoning off laptops: weights and KV cache. Neutrino-2 attacks both, but the more interesting claim is the kernel. Decode is memory-bandwidth bound — every generated token streams the active weights through every pass of the loop. A runtime that unpacks compressed weights back to 16 bits before each matrix multiply hands back exactly the 11× it just won. Reading 1.45-bit weights inside the multiply is what makes the byte savings reach the silicon, and why the model runs only in the vendor's own stack.

The headline claim is 98.8% on a looped architecture. Loops amplify quantization error, so if 1.45 bits per weight holds there, the folk rule that sub-2-bit "collapses on long chains" is narrower than assumed. But retention is not uniform: 92.03% on GPQA-Diamond and 96.42% on strict IFEval. An average across nine suites hides where the damage lands.

What cannot be checked is the method: no format name, no bit allocation, no calibration procedure, no error analysis. The inference engine is closed source, and Neutrino-2 does not run in llama.cpp or MLX. A compressed checkpoint whose recipe is unpublished is not a reproducible artifact in the GGUF sense: you can download it, but the claim can only be retested as a whole, black box.

## Impact

The license matters. Weights ship under the Fermion Community License 1.1: free for research, education and personal use; free for companies under $1M revenue and $1M funding with a one-time registration; commercial license above that. The base model is Apache-2.0, and a permissive license does allow a derivative to be relicensed — but "open-weight" is doing much less work than it did a year ago, and startups at seed stage are already priced out.

Expect two follow-on effects. First, pressure for a port into llama.cpp or MLX, which cannot exist until someone reproduces the low-bit format outside the vendor's kernels. Second, more sub-2-bit launches — Majorana-1, Bonsai 2.5, LookAtMyQuant, Loyal, Unsloth — each with self-reported retention on a vendor-chosen suite. Neutrino-2's table skips agentic benchmarks like Terminal Bench and benches against Mistral 3 and 4 rather than 5. Treat 98.8% as a strong claim awaiting an independent harness. The early signal is mixed: one commenter reproduced the throughput on an M5 Pro (50.3 tok/s plain, 102.1 structured; 6.3–6.5 GB at 131K), while others reported loops and garbled output at low bit — the exact failure the release claims to have fixed.

Either way the baseline moved: a 4.8 GB file, not a 40 GB one, is now what "local reasoning model" can mean.

---

*Published by [9D量子 Tech Insights](https://github.com/robin202208/nine-under-tech-insights) | Source: [Fermion Research](https://www.fermionresearch.com/research/neutrino-2/) | HN Discussion: [709 points, 325 comments](https://news.ycombinator.com/item?id=51033885)*
