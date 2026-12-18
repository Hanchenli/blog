---
title: "How GPT-6.3 Astra Beat Me on My Own Paper (Continuum) on FrontierCS-2"
date: 2026-12-17
description: "On FrontierCS-2, 32 out of 33 frontier models failed to beat our Continuum baseline on vLLM. GPT-6.3 Astra beat it in 500 lines of Python."
author: "Hanchen Li"
tags: ["LLM", "Inference", "Agents", "KV Cache", "vLLM", "FrontierCS", "Systems"]
categories: ["general"]
cover:
    image: images/astra_continuum/main.png
    alt: "Continuum Explicit TTL Pinning vs. GPT-6.3 Astra Pin-Free Admission"
    relative: false
ShowToc: true
TocOpen: false
---

Agent serving was a popular area when I started my PhD in 2026. For the beginning of my PhD, we wrote a paper to optimize the inference engine by changing the KV cache scheduling logic. We later turned it into a task in FrontierCS-2.

On [FrontierCS-2](https://huggingface.co/datasets/FrontierCS2/FrontierCS-2-runs)'s `vllm_llm_serving_optimization` task, 33 frontier models were asked to accelerate unmodified vLLM 0.11.0 serving `Qwen/Qwen3-Coder-30B-A3B-Instruct` on a single H100 using Python-only edits. The reference baseline they had to beat is [Continuum](https://arxiv.org/abs/2511.02230), our job-aware agent serving system that pins KV cache blocks across tool calls using a time-to-live (TTL). Thirty-two of the 33 models failed to clear the reference gate. Only **GPT-6.3 Astra (`astra63`)** passed all 20 of 20 checks, scoring **27.28 (#1 of 33)** with a **3.09×** end-to-end speedup on SWE-bench and **1.12×** on BFCL v4 — all in a 500-line Python patch, without pinning a single KV block or using FP8 quantization.

In this post, I want to walk through how the benchmark works, why 32 other frontier models fell into predictable traps, and why GPT-6.3 Astra beat both Continuum and the rest of the [FrontierCS-2 runs](https://huggingface.co/datasets/FrontierCS2/FrontierCS-2-runs): instead of attacking just one bottleneck, it combined **KV cache scheduling**, **speculative decoding**, and **prefill/decode kernel optimization** in the same patch.

> **TL;DR**
>
> 1. **Combining three big areas is what won.** Most competing solutions on FrontierCS-2 focused on a single layer — usually KV cache scheduling — and plateaued around ~2.0×. GPT-6.3 Astra put KV cache admission, speculative decoding, and prefill/decode kernel optimization together in one 500-line patch.
> 2. **KV cache scheduling: admission control beats explicit pinning.** Instead of modifying `BlockPool` or requiring a client `program_id`, soft admission control matches Continuum's 80%–87% prefix hit rate with zero deadlock risk.
> 3. **Speculative decoding + kernel tuning break the scheduling ceiling.** Pairing admission control with MoE-aware lossless suffix speculation, H100 prefill Triton kernel tuning, and dense small-batch CUDA graphs pushed SWE-bench to `3.09×` while keeping BFCL ahead of reference (`1.12×`).
> 4. **Strict SLA gates punish shortcuts.** FP8 KV quantization and CPU KV swapping gave competing models flashy headline SWE numbers, only to fail correctness or blow up p99 to 5.4 hours.


## The Task and the Continuum Reference

To understand why this benchmark is hard, you first have to look at what the judge is actually running. The harness serves `Qwen/Qwen3-Coder-30B-A3B-Instruct` — a 128-expert sparse Mixture-of-Experts (MoE) model that activates 8 experts per token — on a single H100 GPU, and replays two very different multi-turn agent workloads end-to-end with live tool execution:

- **SWE-bench (48 coding conversations):** 10k–30k+ token histories with heavy container bash pauses between turns.
- **BFCL v4 (155 tool-use conversations):** short, snappy turns with ~1s geometric mean latency.

Each workload is evaluated under both a public and a hidden arrival schedule, totaling **406 evaluated instances**. The rules are strict: agents can only edit allowlisted Python files. Custom CUDA kernels, model weight modifications, and benchmark-specific hacks are all forbidden.

Passing (`beats_reference`) requires clearing **five independent gates on all four load groups** — 20 checks in total, with no cross-group compensation allowed:

1. **Correctness** within 5% of the reference median.
2. **p90, p95, and p99 latency** strictly below the *minimum* across three reference captures.
3. **`paired_timing` strictly above `1.0×`**, defined as the per-instance geometric mean speedup over the fastest of the three reference captures.

So what goes wrong in vanilla vLLM here? Under 48-way SWE-bench concurrency, vanilla vLLM thrashes badly. As I discussed in my earlier [KV cache agent post](../kv_agent/), when a conversation finishes a turn with a tool call, vLLM frees its KV blocks back into the LRU pool. While the container is busy running bash, vLLM's FCFS scheduler happily admits a cold conversation whose prefill evicts those warm blocks. Milliseconds later, the paused conversation comes back from bash, misses the prefix cache, and triggers a full re-prefill and preemption cascade.

In [Continuum](https://arxiv.org/abs/2511.02230), we solved this by making the scheduler job-aware: it tracks each conversation's `program_id`, parses tool calls to estimate per-tool empirical duration CDFs `P(τ, f)`, and explicitly pins a finished request's KV blocks in GPU memory for an optimal TTL:

> `τ* = argmax_τ [ P(τ, f) · (T · η + Prefill-Reload(r)) - τ ]`

Paired with program-level FCFS and reverse-arrival unpinning to prevent memory deadlocks, the Continuum reference achieves **2.20×** over vanilla vLLM on `swe/public`, **1.50×** on `swe/hidden`, **1.10×** on `bfcl/public`, and **1.08×** on `bfcl/hidden`.

![Multi-Turn KV Cache Dynamics: Vanilla vs Continuum vs GPT-6.3 Astra](../../images/astra_continuum/fig1_kv_thrashing_vs_continuum_vs_astra63.png)

*Figure 1. Multi-turn KV cache dynamics across vanilla vLLM, the Continuum paper reference, and GPT-6.3 Astra's pin-free working-set admission.*

## Why 32 of 33 Models Failed

What surprised me most when looking across all 33 runs is that *diagnosing* the problem was not the hard part. Most top models immediately spotted KV cache thrashing and managed to push local SWE prefix cache hit rates up to 80%–88%. Yet 32 of them still failed the reference gate. Across the leaderboard, their failures cluster into three very concrete traps (Figure 2).

### 1. The SWE–BFCL Trade-off

Ranks #2 through #6 were largely knocked out by optimizing hard for long-context SWE-bench while hurting short-latency BFCL v4:

- **Qwen 3.8 Max (#5, score 22.26, 12/20 checks)** shipped a single-line patch (`cache_dtype="fp8"`) that doubled KV capacity and lifted SWE to **2.43×** — yet FP8 overhead slowed BFCL to **0.99×** and failed all 8 BFCL checks.
- **GPT-6.1 Sol (#4, score 23.92, 12/20 checks)** pushed SWE all the way to **2.67×**, but dropped BFCL to **0.94×** (`0.83×` vs. reference on `bfcl/public`).
- **Sonnet 5.5 (#6, 15/20 checks)** failed 5 BFCL checks.
- **Gemini 4 (#2, 15/20 checks)** actually passed all 4 `paired_timing` gates, but still missed 5 tail latency checks.

### 2. KV Cache Scheduling Alone Hits a ~2.0× Ceiling

Two models played the scheduling game cleanly and came agonizingly close. **Fable 5.1 (#7, score 20.10)** and **GPT-6 Astra (#9, score 18.65)** both avoided BFCL regressions and passed **19 of 20 checks**, clearing every single correctness and tail-latency gate.

Both missed the exact same check: `swe/public` `paired_timing` (**0.859×** and **0.940×** vs. reference). The lesson here is sharp: solving KV cache scheduling stops preemptions and rescues the worst tail conversations (cleaning up p90/p95/p99), but without speeding up decoding or kernel execution, average SWE latency plateaus around **1.9×–2.1×** — just short of Continuum's `2.20×` bar.

### 3. Lossy Shortcuts and Heavy Memory Machinery

Finally, several models reached for aggressive memory tricks that broke either accuracy or tail SLAs:

- **Happy Llama (#3, 13/20 checks)** paired block pinning with FP8 KV cache and failed `swe/public` correctness (5 vs. 6 required).
- **Opus 5.5 (#8, 8/20 checks)** built a 96 GiB CPU KV swap engine whose PCIe contention blew up `swe/hidden` p99 to **19,566 seconds** — **5.4 hours** against a 419.9s limit.
- **Neon-AGY (#10, 15/20 checks)** wrote a massive **189 KB** patch whose complexity dragged `paired_timing` down to 1/4.

![Reference checks passed out of 20 across top 10 models](../../images/astra_continuum/fig2_leaderboard_seesaw_33_models.png)

*Figure 2. Reference checks passed out of 20 for the top 10 submissions on FrontierCS-2. Only GPT-6.3 Astra cleared all 20; the two 19/20 near misses (Fable 5.1 and GPT-6 Astra) solved scheduling cleanly but hit the ~2.0× SWE ceiling.*

## Why GPT-6.3 Astra Won: Three Big Areas in One Patch

Looking across the [FrontierCS-2 submissions](https://huggingface.co/datasets/FrontierCS2/FrontierCS-2-runs), the real reason GPT-6.3 Astra cleared 20/20 where everyone else stalled is not any single clever trick. It is that Astra attacked **three distinct layers of LLM serving in the same 500-line patch** (pure BF16, default memory utilization, 7 Python files), while other models focused on just one area or made lossy tradeoffs:

1. **KV cache scheduling** — via pin-free admission control.
2. **Speculative decoding** — via MoE-aware lossless suffix speculation.
3. **Prefill and decode kernel optimization** — via H100 MoE Triton kernel tuning and dense small-batch CUDA graphs.

Below, I break down each big area and the specific design choice Astra made inside it (Figure 3).

![Three serving layers combined in GPT-6.3 Astra's 500-line patch](../../images/astra_continuum/fig3_astra63_four_pillars.png)

*Figure 3. The three serving layers combined in GPT-6.3 Astra's 500-line patch and their combined result on FrontierCS-2.*

### 1. KV Cache Scheduling: Pin-Free Admission Control

This is the area that made me sit back and rethink our own Continuum design.

In multi-turn agent serving, the core scheduling problem is preventing cold incoming conversations from evicting the warm KV prefixes of conversations paused on a tool call. In Continuum, we solved this at the **memory allocator level**: track each conversation's `program_id`, estimate tool durations, explicitly pin KV blocks out of the LRU pool, and carefully unpin in reverse arrival order so GPU memory cannot deadlock.

GPT-6.3 Astra stays in the same big area (KV cache scheduling), but takes a much simpler sub-approach: **soft admission control** (`admission.py`, 121 lines) without touching `BlockPool` at all. Rather than pinning blocks, Astra keeps every finished request's KV blocks unpinned in vLLM's normal LRU pool and simply gates when cold requests are allowed in:

- **Protect recently freed prefixes:** Whenever a turn finishes, the scheduler temporarily reserves its released KV capacity for a short sliding window plus a small growth buffer for next-turn tool outputs. Cold requests have to fit *around* that reserve before they are admitted.
- **Let warm continuations through:** Returning multi-turn requests that already have a large prefix hit in cache bypass the soft gate and get a bounded priority boost.
- **Leave short single-turn workloads alone:** Short, low-concurrency requests take an `O(1)` fast path with no prefix probing, protecting BFCL's ~1s turns from scheduler overhead.

The architectural payoff is huge. Warm blocks stay intact during brief tool pauses, yet if a conversation actually disappears or a cold request waits too long, the system moves on automatically — **no block pinning, no client `program_id`, and no deadlock surface**. In controlled H100 stress tests, this admission policy alone raised the prefix cache hit rate from **17.6% to 79.5%–86.6%**, eliminated all **26 preemptions**, and cut 36-conversation geometric mean latency from **23.80s to 12.30s**.

### 2. Speculative Decoding: MoE-Aware Lossless Suffix Speculation

Remember why Fable 5.1 and GPT-6 Astra stalled at 19/20: once KV cache scheduling eliminates re-prefill thrashing, decoding becomes the bottleneck and end-to-end SWE speedup tops out near `2.0×`.

To break past that ceiling, Astra adds **speculative decoding** — specifically, **lossless suffix (n-gram) lookup speculation** (`lookup.py`, `lookup_batch.py`). Agent outputs are full of structured repetition (JSON tool schemas, file paths, repeated code edits), so Astra indexes short token suffixes both within each active conversation and across a shared rolling ring of recent outputs.

What makes this design effective on `Qwen3-Coder-30B-A3B` is that it is **MoE-aware**:

- On a 128-expert sparse MoE, a wrong draft token isn't free — it activates extra experts from HBM and slows down the whole batch. Astra therefore suppresses ambiguous matches once the batch size grows, avoiding wasted expert loads.
- Conversely, right at the end of a completed prefill — when many experts are already being streamed from HBM anyway — the scheduler piggybacks opening draft tokens almost for free.
- All drafts are verified through vLLM's normal target sampler, keeping generation **100% lossless** (exact target distribution even at `temperature > 0`) so correctness never degrades.

### 3. Prefill & Decode Kernel Optimization: H100 MoE Triton Tuning and Dense CUDA Graphs

Finally, even under Python-only rules (no custom C++/CUDA kernels), two critical execution layers in vLLM live in Python: **Triton kernel launch configs** for prefill and **CUDA graph capture** for decode. Astra optimizes both specifically for a 128-expert BF16 MoE on H100:

- **Prefill Triton kernel tuning:** Astra overrides vLLM's default `fused_moe` Triton tiling configurations across prefill token-count regimes to better utilize H100, and warms up the boundary shapes at startup so live requests never hit a JIT compilation stall mid-benchmark.
- **Dense small-batch CUDA graphs:** Astra captures CUDA graphs densely for small decode batch sizes (`1..24`). On a sparse MoE, padding a small batch up to a coarser graph bucket wastes work by routing idle experts — eliminating that padding directly protects BFCL's short ~1s turns and small SWE decode steps.

## Results

Let's look at how each of these three areas shows up in controlled ablations and the full 406-instance final evaluation (Figures 4 and 5).

In controlled H100 A/B benchmarks holding kernels and CUDA graphs constant, speculative decoding alone speeds up:
- **Structured tool calls:** `2.01×–3.77×` (jumping to **`4.09×`** with prefill-end drafts)
- **Multi-turn code edits:** `1.25×–1.77×`
- **Unpredictable prose:** **`1.003×`** (effectively zero regression)

On the official training harness, the score climbed steadily as each big area was layered in (Figure 4):
- **Job 0** (kernel tuning + dense CUDA graphs): **6.22**
- **Job 1** (+ speculative decoding): **11.02** (flipping reference checks to `10/10`)
- **Job 2** (`be41bdb`, + KV cache admission and prefill-end drafts): **18.22**

Notably, when later, more aggressive edits crashed Job 7, the agent had the discipline to roll back cleanly to commit `be41bdb` for final verification.

![Training score as each layer is added](../../images/astra_continuum/fig5_ablation_climb.png)

*Figure 4. Training harness score progression as each serving layer is added.*

On the final 406-instance evaluation (Figure 5), GPT-6.3 Astra beat Continuum across every single load group and cleared all 20 of 20 checks:

![End-to-end speedup over vanilla vLLM across 406 instances](../../images/astra_continuum/fig4_ablation_and_final_eval.png)

*Figure 5. End-to-end speedup over vanilla vLLM across all four evaluation groups (406 instances total).*

| Load group (instances) | Continuum ref (vs. vanilla) | GPT-6.3 Astra (vs. vanilla) | Paired vs. ref | Checks |
| --- | ---: | ---: | ---: | :---: |
| SWE / public (48) | 2.198× | **3.060×** | **1.392×** | 5 / 5 |
| SWE / hidden (48) | 1.498× | **3.130×** | **2.089×** | 5 / 5 |
| BFCL / public (155) | 1.098× | **1.109×** | **1.010×** | 5 / 5 |
| BFCL / hidden (155) | 1.079× | **1.136×** | **1.053×** | 5 / 5 |

## Conclusion

The surprising thing in this blog is mainly AI can be good at multiple parts of the stack at once, while humans usually only specialize in one. When we wrote Continuum, we focused on scheduling and left speculative decoding and GPU kernels alone. It is hard to say whether the solution can contribute much to research, but rather it demonstrates how much the model is capable of optimizing for an engineering goal once the objective becomes clear. 