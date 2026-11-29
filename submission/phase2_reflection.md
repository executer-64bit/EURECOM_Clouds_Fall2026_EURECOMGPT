# Phase 2 — Reflection: where does parallelism stop helping?

Copy this file to `submission/phase2_reflection.md`, fill in every answer slot, and commit it:

```bash
cp phase-2-tiny-gpt/reflection_template.md submission/phase2_reflection.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**, they are how the
grader finds your answers. Anything you write outside the markers is ignored, so add extra
prose, tables or your threading plot freely.

Numbers in section 1 must **match `submission/phase2_report.json`** — copy them across, do not
retype from memory; they are checked against it.

---

## 1. Your measurements

| | Value |
|---|---|
| Naive attention, ms (`attention.naive_ms`) | <!--answer:attn_naive_ms-->257.348<!--/answer--> |
| Vectorized attention, ms (`attention.vectorized_ms`) | <!--answer:attn_vectorized_ms-->1.083<!--/answer--> |
| CPU training, ms for 100 steps (`devices.cpu_ms`) | <!--answer:cpu_ms-->449088.4<!--/answer--> |
| GPU training, ms for 100 steps (`devices.gpu_ms`) | <!--answer:gpu_ms-->13640.8<!--/answer--> |
| Final training loss (`training.final_loss`) | <!--answer:final_loss-->1.4725<!--/answer--> |

**The thread sweep.** Give your four timings from `threads` — 1, 2, 4 and 8 threads — and say
which count was fastest. (verbatim: the numbers, in order)

<!--answer:thread_sweep-->
2200.919, 2683.816, 2169.866, 2402.288 (4 threads was fastest)
<!--/answer-->

---

## 2. Intra-node parallelism, three ways

**Why vectorizing wins.** Both attention implementations do the same arithmetic and produce the
same result (the unit test checks that). Explain where the naive version's time actually goes,
and what the vectorized one does differently — in terms of the machine, not the Python.
(~70 words)

<!--answer:vectorization_why-->
The naive version executes scalar instructions one float at a time, so heavy memory-access latency, poor spatial locality, and frequent cache misses alongside branch prediction overhead. The vectorized implementation delegates contiguous memory blocks to an AVX-enabled. It utilizes wide SIMD vector registers to execute identical floating-point operations across multiple data elements simultaneously per CPU cycle while maximizing L1/L2 cache line utilization.
<!--/answer-->

**Where the thread curve flattens, and why.** Using your sweep: more threads stopped helping —
or started hurting — at some point. Say where, and give the reason. Your Colab runtime's vCPU
count is part of the answer; so is what the threads have to coordinate on. (~80 words)

<!--answer:threading_plateau-->
The thread curve essentially flattened immediately and began hurting beyond 4 threads (peaking slightly at 4 threads with 2169.866 ms before going to 2402.288 ms at 8 threads). A standard Colab T4 runtime only provisions 2 physical vCPUs. Spawning 4 or 8 threads causes oversubscription, forcing the OS scheduler into expensive context switching. Furthermore, threads must synchronize via barriers after every small matrix operation for shared L2/L3 cache bandwidth, outweighing the compute gains.
<!--/answer-->

**What made the GPU faster.** The model, the data and the step count were identical; only the
device changed. Say what about a transformer training step suits a GPU, and name one workload
that would *not* see this speed-up. (~70 words)

<!--answer:gpu_why-->
Transformer training relies heavily on large, dense matrix multiplications (GEMMs) and element-wise activations across batches, sequences, and attention heads. A T4 GPU features thousands of CUDA cores and specialized Tensor Cores with high memory bandwidth, allowing it to execute these independent operations massively in parallel. Conversely, workloads with strict sequential data dependencies—such as autoregressive token-by-token generation with batch size 1 or graph traversal algorithms—would not see this speed-up.
<!--/answer-->

---

## 3. The question

**Where does parallelism stop helping, and why?** Pull the three experiments together. Your
answer should distinguish the *kinds* of limit you met — work that cannot be divided, hardware
you do not have, coordination that costs more than it saves, data that has to move — and say
which one bound each experiment. One concrete number from section 1 per claim. (~150 words)

<!--answer:parallelism_limit-->
Parallelism stops helping when architectural bottlenecks shift from raw compute to hardware limits, synchronization overhead, or sequential dependencies. 

1. **No more divisible work & memory latency:** Vectorization went a massive drop from 257.348 ms to 1.083 ms via SIMD, stopping only at the single-core register width and sequential control-flow limits.
2. **Hardware you do not have & coordination costs:** In the thread sweep, moving from 1 thread (2200.919 ms) to 8 threads (2402.288 ms) actually degraded performance. Because the Colab VM only provides 2 vCPUs, excess threads caused OS context-switching, thread-pool barrier synchronization, and cache contention that cost more than the parallel work saved.
3. **Data movement & sequential steps:** Shifting to the T4 GPU dropped 100-step training from 449088.4 ms to 13640.8 ms, yet parallelism remained bounded by sequential step dependencies (each step requires the previous weights) and host-to-device PCIe data transfers.
<!--/answer-->

**What you would measure next.** One experiment this phase did not run that would sharpen the
answer, and what result would change your mind. (~50 words)

<!--answer:next_experiment-->
I would sweep batch sizes (e.g., 1, 4, 16, 64, 256) on the GPU to isolate kernel launch and PCIe data-transfer overhead from compute saturation. If batch size 1 showed almost no speed-up over CPU, it would confirm that data movement and launch latency—not compute—dominate small-scale GPU execution.
<!--/answer-->
