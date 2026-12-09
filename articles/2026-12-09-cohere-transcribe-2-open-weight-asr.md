# Open-Weight Speech Recognition Closed the Gap. The Hard Part Was Serving.

> Cohere's Transcribe 2 tops the open ASR leaderboards, ships a 450M edge model, and turns word timestamps into a near-free byproduct of the serving stack.

## What Happened

On December 7, Cohere released Transcribe 2 and Transcribe 2 Nano, two Apache 2.0 speech-recognition models delivered as open weights on Hugging Face. The larger model carries 2 billion parameters; Nano is 450 million. Both are conformer-based encoder-decoder networks, rebuilt around a new FastConformer variant that swaps in RoPE positional encodings, RMSNorm, and SwiGLU feed-forward blocks, paired with a grouped-query-attention (GQA) decoder. Training starts from scratch across 14 languages — ten European, four Asia-Pacific, plus Arabic — using a supervised cross-entropy objective, while word-level timestamps are produced by a separate Bayes Risk CTC head instead of a bolted-on aligner.

The accuracy claims are concrete. On the seven public English datasets of the Hugging Face Open ASR Leaderboard, Transcribe 2 posts 4.39% word error rate — 1.87 points better than the March Cohere Transcribe and 3.45 points better than Whisper large-v3. Across six European languages it averages 2.55%, and on FLEURS (14 languages) 2.99%, more than 40% below both Whisper and NVIDIA's Nemotron 3.5. It also leads on far-field and multi-speaker audio, reaching 13.26% WER on CHiME-6 — roughly 35% below Whisper — and on mid-sentence code-switching. The 450M Nano is the surprise: it beats ElevenLabs Scribe v3 and Mistral Voxtral Mini on English (5.22% WER) and outperforms every sub-1B model Cohere tested on five of six benchmarks.

## Why It Matters

Open-weight ASR has usually meant a trade: acceptable accuracy in exchange for control, privacy, and no per-minute API bill. Transcribe 2 narrows the accuracy half of that trade almost to noise. It is the top open-weight entrant on the Open ASR Leaderboard, and on the six-language track it sits just 0.10 points behind ElevenLabs' proprietary Scribe v3 — close enough that the deciding factor becomes deployment, not quality.

The more interesting engineering is on the serving side, where ASR has lagged LLM infrastructure. Cohere implemented the architecture in vLLM and reported a 2.5× throughput gain on long audio with no accuracy loss, then added forced-alignment word timestamps — a feature vLLM did not natively support — at only 8% throughput cost for the 2B model. The result is 4,310× real-time serving on a single H100 (8,120× for Nano), against 3,479× for Whisper large-v3-turbo and 880× for Nemotron at FP8. Batch throughput exceeds 8,700× real time, and 20,000× for Nano.

That reframes the frontier. When accuracy is roughly settled and one model can transcribe a day of audio in seconds on one GPU, the meaningful variables become cost per audio-hour, edge latency, and feature completeness: automatic language detection (which shifts WER by at most 0.37 points), verbatim-versus-clean output, and timestamps that make recordings searchable. The gains are largest for the workloads that were previously painful — long earnings calls, noisy customer-service recordings, and accented or code-switched speech.

## Impact

For developers, an Apache 2.0 model that approaches proprietary quality removes a vendor-lock decision: run it on-device, inside a private VPC, or through an API at $0.000025 per second of audio. For the dictation ecosystem — Superwhisper, Handy, Spokenly — a 450M model that is nearly instant on a laptop makes local, private transcription the default rather than a compromise. For the ASR market, the pressure falls less on Whisper's open weights than on closed transcription APIs that now compete with a free model whose serving cost is measured in GPU-seconds.

The caveat is that "open caught up" is a leaderboard statement. The strongest proprietary systems still hold a thin edge, and a single WER average hides per-domain failures such as heavy accents or rare vocabulary. But the direction is unmistakable: speech recognition is becoming another commodity inference workload, and the winners will be decided by throughput and tooling rather than benchmark bragging rights.

---

*Published by [9D量子 Tech Insights](https://github.com/robin202208/nine-under-tech-insights) | Source: [Cohere: Introducing Transcribe 2](https://cohere.com/blog/transcribe-2) | HN Discussion: [436 points, 122 comments](https://news.ycombinator.com/item?id=50799662)*
