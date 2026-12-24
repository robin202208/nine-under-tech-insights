# Ordinary Rust Beat Hand-Tuned CUDA on Five NVIDIA GPUs, With No GPU Code In It

> Map each Rust thread to a warp and each SIMD lane to a lane, and a CPU library becomes a GPU kernel. VectorWare ran an open-source Smith–Waterman implementation against the reference CUDA version — and won on every card it tested.

## What Happened

On December 23, VectorWare — a year-old company describing itself as "the first GPU-native software company" — published benchmark results for `hyalite`, an open-source Rust Smith–Waterman library written for CPUs. Compiled with their toolchain and run on NVIDIA hardware, it beat CUDASW++ 4.0, the reference hand-written CUDA implementation published in 2024 by researchers at Johannes Gutenberg University Mainz with NVIDIA engineers. The margin, in GCUPS (billions of cell updates per second): GB10 in the DGX Spark 1,629 → 1,925 (+18%), H100 4,073 → 4,727 (+16%), B200 4,325 → 5,009 (+16%), L40S +6%, A100 +4%. On B200, H100 and A100 it also drew 6–14% less power at the same clock.

The Rust source contains no `unsafe`, no GPU intrinsics, no per-generation branches. The same file builds for CPU and GPU, and after the changes it runs more than three times faster on the CPU too. The mapping does the work: one `std::thread` becomes one warp, and each lane of a portable `Simd<f32, 32>` becomes one of the warp's 32 lanes. Rust's standard library, threads, async/await and portable SIMD all run on the GPU.

That makes CPU performance rules into GPU rules. An unmodified Mandelbrot program ran about 10× faster on the DGX Spark's GPU than its CPU. The `blake3` hash crate compiled and produced identical digests without edits, but ran slower than on the CPU until its CPU-specific intrinsics were swapped for portable SIMD: 76.8 GB/s on GPU against 31.3 GB/s on CPU. Giving each thread 2 MiB chunks instead of a few kilobytes took it to 95 GB/s; reading longer contiguous runs and rearranging in registers reached 103.3 GB/s, 3.3× the CPU.

## Why It Matters

CUDA's model — one thread is one lane, kernels live in a separate language, tuned per GPU generation — is the odd one out. A warp is a 32-lane vector unit with a scheduler; accept that framing and thread-to-warp, lane-to-lane is the natural mapping, and the precondition for GPU-ready code is something `std::simd` already expresses. Commenters split along that line: one called SIMD-to-GPU translation a vectorisation pass compilers have done for years, another noted that the changes which sped up the GPU path also sped up the CPU path.

What is new is the evidence, not the idea. NVIDIA's cuTile Rust in June made GPU kernels memory-safe via a tile-based DSL at 91% of peak bandwidth; this claim is flatter — no kernel language at all, one source, five GPUs. The comparison used CUDASW++'s own datasets and timed region, and dozens of each GPU model to discount run-to-run variance. hyalite's changes were portable SIMD plus the search method CUDASW++ uses to keep threads busy.

The friction is the Rust ecosystem. Portable SIMD is still nightly-only, so most crates ship CPU-specific intrinsics that stop at the CPU boundary — VectorWare's next step is to translate those automatically. And 18% is on a dynamic-programming kernel NVIDIA added dedicated DPX instructions for; the post has no matmul or attention result. VectorWare says training and inference numbers come later, that it will make money from its own inference, training and RL workloads rather than selling a compiler, and it has published no compiler download or license.

## Impact

The cheap experiment for a library author is a code change, not a port: portable SIMD, `std::thread`, a 32-lane vector type, then run the same source on a GPU. blake3's 2.5× → 3× → 3.3× progression suggests most of the gain came from ordinary CPU hygiene rather than GPU knowledge.

The underrated part for teams maintaining kernel copies is correctness: one file, one test suite, and a CPU build that can act as an oracle for the GPU run. Commenters keeping safe-Rust, Metal and CUDA/NVRTC copies in bit-exact parity said as much.

The open questions are the backend and the ceiling. Metal and AMD were the first requests; the author pointed to multi-language plans. But an edge on one DP kernel is a proof point, not a moat — whether tensor-core workloads follow is the claim still to test.

---

*Published by [9D量子 Tech Insights](https://github.com/robin202208/nine-under-tech-insights) | Source: [Beating optimized CUDA with ordinary Rust (VectorWare)](https://www.vectorware.com/blog/beating-cuda-with-ordinary-rust/) | HN Discussion: [298 points, 121 comments](https://news.ycombinator.com/item?id=51025260)*
