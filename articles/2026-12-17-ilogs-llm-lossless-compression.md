# A Gigabyte of Agent Logs in 19 Minutes: LLM Compression Leaves the Lab

> Language models beat every classical compressor on text, then took days per gigabyte. A pruned 0.6B model, speculative unzipping and GPU arithmetic coding bring it to minutes — bit-exact across machines.

## What Happened

On December 15, Voyage AI released ilogs, an open-source (Apache 2.0) Python package that makes language-model compression practical. The premise is old: an LM assigns a probability to every next token, an arithmetic coder spends roughly −log p bits on it, and repeated log boilerplate compresses far below gzip. The problem has always been speed: prior LM compressors reported 9.5 days for 10 MB, or weeks per gigabyte with a 35B model.

ilogs reports 12.6x compression at roughly 19 minutes for zip plus unzip per gigabyte, on 8 CPU cores and one H100 — 26x faster than the strongest classical baseline, paq8px -8 (8.7x ratio, 8.1 hours), and 1.4x better compression on agent logs and Wikipedia. At a 10x ratio it is 138x faster than the fastest baseline that reaches it.

Three layers do the work. The model is Qwen3-0.6B-Base pruned from 28 to 13 layers by distillation, fine-tuned on 5.9B tokens from 65 sources weighted toward agent logs, with most layers attending only to the last 53 tokens, a 4,096-entry token-pair dictionary that lets one step code two tokens, and integer weights, activations and cache. The engine pre-processes input: JSON lines are compacted, long exact repeats of 48+ tokens become references, and timestamps, hex strings, UUIDs and base64 go to LZMA side streams. On the way out, repeated commands are drafted — up to 8 tokens that followed the same command last time — and the GPU verifies the whole draft in one pass, as speculative decoding does. Inputs split into segments of up to 16K tokens so thousands of streams decode in parallel.

The last layer is an inference engine written in Triton: arithmetic coding runs on the GPU, each unzip step is one CUDA graph, and every operation is integer. That makes archives portable — files zipped on an H100 unzipped byte-for-byte on an M5 Max in all seven tests, about 11x slower, but still faster than paq8px on the same laptop.

Ablations: base Qwen3 instead of the pruned model, 13.2x but 5.8 hours per GB; no custom engine, 10.6x in 26 minutes; vLLM in floating point, 12.6x in 31 minutes. Limitations are stated plainly: far slower than gzip, the 400 MB model excluded from the reported ratio, text only, and on Loghub system logs bespoke log compressors still win.

## Why It Matters

Two bottlenecks separated LM compression from practice: compute, and the fact that decoding is inherently one token at a time. ilogs treats compression as an inference workload, and every serving trick applies — batching, speculative drafts, CUDA graphs, integer kernels. That reframes the cost: about $3 of H100 time per gigabyte to unzip, a fixed model cost amortized across an archive.

A subtler lesson is that a compressor is a file format. An archive must decode years from now, on hardware you do not own. Floating-point results depend on batch size, so a coder written over floating probabilities can drift between encode and decode; prior methods compensated by making coders tolerant of small disagreements. ilogs removes the disagreement instead, by making the entire pipeline integer-exact. That is format discipline, not a modeling claim, and it is why GPU zipping can be trusted.

The split between structure and learning is equally instructive. Where logs follow a template, explicit rules still win. Where text is machine-written but un-templated — shell transcripts, tool JSON, mixed stdout — the model wins. That is where agent traces live now: one incident alone produced logs reported at roughly 10,000x the size of Wikipedia's text. Storing those for audit stops being a rounding error.

## Impact

For teams that retain agent traces for security review, a 12.6x codec at minutes per gigabyte on one GPU turns archival from a disk budget into a compute schedule — and the authors note the cheapest place to zip may be a consumer GPU. Not a gzip replacement; a cold tier for write-once, read-rarely logs.

For serving engineers, the ablation is the signal: vLLM in floating point was 1.6x slower than custom kernels. Compression is an inference product with its own kernel layer, and existing stacks do not hand it to you.

For the wider field, the honest accounting matters. Excluding model size from the ratio is a fair criticism; the 400 MB model amortizes only over large archives. The stated direction — store, screen and monitor agent logs — bets that compression is now a monitoring primitive.

---

*Published by [9D量子 Tech Insights](https://github.com/robin202208/nine-under-tech-insights) | Source: [Way faster lossless compression with LLMs](https://blog.voyageai.com/2026/12/15/way-faster-lossless-compression-with-llms/) | HN Discussion: [192 points, 101 comments](https://news.ycombinator.com/item?id=50913660)*
