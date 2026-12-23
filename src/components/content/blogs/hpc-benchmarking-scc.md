---
kind: research
title: "One Node, Studied From the Silicon Up: Benchmarking for the Student Cluster Competition and After"
date: "2026-11-30"
author: Saurav Rijal
summary: "With Texas State's team at SCC Connect 2026, the remote track of the SC26 Student Cluster Competition, I benchmarked a two-socket, two-H100 node, found a faulty memory socket before tuning, scaled a GPU fluid-dynamics code, and then used the same machine for three studies on how benchmarks mislead."
tags:
  - research
  - hpc
  - benchmarking
  - gpu
  - mpi
  - performance
featured: true
coverImage: "/projects/hpc/mfc-vorticity.jpg"
visuals:
  - type: bars
    after: "The memory fault I found before tuning anything"
    title: "STREAM Triad memory bandwidth by placement, before and after the reboot"
    unit: "GB/s"
    max: 480
    caption: "Same node, same binary. 32 threads per socket test, 64 for the full node. Theoretical DDR5 peak is 665.6 GB/s."
    data:
      - { label: "Socket 0, own memory · before", value: 229.5, display: "229.5" }
      - { label: "Socket 1, own memory · before", value: 82.8, display: "82.8", note: "36% of socket 0, on identical DIMMs." }
      - { label: "Full node · before", value: 165.2, display: "165.2" }
      - { label: "Socket 1, own memory · after", value: 232.2, display: "232.2" }
      - { label: "Full node · after", value: 461.0, display: "461.0", note: "2.8× the pre-reboot number, and 99.2% of the two sockets measured separately." }
  - type: bars
    after: "Tuning, one variable at a time"
    title: "CPU HPL (LINPACK) tuning ladder"
    unit: "TFLOP/s"
    max: 5
    reference: { label: "Peak at the clock actually measured under load", value: 4.70, display: "4.70" }
    caption: "Each step changes one setting; a setting is kept only if it helps. Final: best of three validated runs."
    data:
      - { label: "Baseline (N 100k, NB 384, 1×2)", value: 3.829, display: "3.829" }
      - { label: "Free my own page cache", value: 4.112, display: "4.112", note: "+7.4%, without root." }
      - { label: "Block size 576", value: 4.138, display: "4.138" }
      - { label: "Process grid 2×1", value: 4.247, display: "4.247" }
      - { label: "Broadcast algorithm 0", value: 4.273, display: "4.273" }
      - { label: "Final, N 150k (best of 3)", value: 4.315, display: "4.315", note: "84.3% of base-clock peak, 91.8% of measured-clock peak." }
  - type: bars
    after: "Tuning, one variable at a time"
    title: "NCCL GPU-to-GPU bandwidth (AllGather, 8 GB messages)"
    unit: "GB/s"
    max: 330
    reference: { label: "NVLink rate, 12 links", value: 318.7, display: "318.7" }
    data:
      - { label: "Stock (16 channels)", value: 197.3, display: "197.3" }
      - { label: "Pinned to the GPUs' socket", value: 192.1, display: "192.1", note: "No help: rejected." }
      - { label: "32 channels", value: 229.1, display: "229.1" }
      - { label: "64 channels (the cap)", value: 245.8, display: "245.8", note: "+24.6% over stock. ReduceScatter gained 28.8%." }
  - type: bars
    after: "Application: a real fluid-dynamics code"
    title: "MFC strong scaling on CPU cores (200³ grid)"
    unit: "s/step"
    max: 16
    caption: "Same problem, more MPI ranks. Lower is better."
    data:
      - { label: "1 rank", value: 15.4, display: "15.4 s" }
      - { label: "8 ranks", value: 2.12, display: "2.12 s", note: "7.3× speedup, 91% efficiency." }
      - { label: "16 ranks", value: 1.10, display: "1.10 s", note: "14× speedup." }
      - { label: "32 ranks", value: 0.622, display: "0.622 s", note: "24.8× speedup, 77% efficiency." }
      - { label: "64 ranks", value: 0.605, display: "0.605 s", note: "Barely faster than 32." }
  - type: pipeline
    kind: "Method"
    after: "How benchmarks lie, and the fixes"
    title: "The measurement rules every result here passed"
    stages:
      - name: "Validate the machine"
        tag: "per-socket STREAM"
        desc: "Measure each part alone before measuring the whole. That is how the bad socket surfaced."
      - name: "One variable"
        tag: "stop under ~1%"
        desc: "Change one setting per run and keep it only if it helps. Stop when gains fall under about 1%."
      - name: "Interleave"
        tag: "shuffled order"
        desc: "Run methods in seeded random order inside each batch, so slow drift in the machine cannot land on one method."
      - name: "Baselines between"
        tag: "every 4th case"
        desc: "Re-measure the no-AI baseline throughout the run and compare against the nearby one, not one from an hour ago."
      - name: "Exclusive rerun"
        tag: "srun --exclusive"
        desc: "Re-run the final matrix with the whole node reserved. Every P1 speedup matched within 0.01."
      - name: "Throw it out"
        tag: "disclose, rerun"
        desc: "When a bug contaminates a round, reject the round, rerun it, and say so in the report."
pull:
  after: "How benchmarks lie, and the fixes"
  text: "Half of performance engineering is finding out which of your own numbers are wrong."
---

# One Node, Studied From the Silicon Up: Benchmarking for the Student Cluster Competition and After

In autumn 2026 I competed with Texas State's team, the Bobcats, in **SCC Connect 2026**, the remote track of the **SC26 Student Cluster Competition**. Each team got one cloud node through NVIDIA LaunchPad and a set of jobs: make standard benchmarks go as fast as they validly can, explain the gap to the theoretical peak, then run and scale a real science application. After the competition I kept using the same node for three research-style studies of my own.

This article follows that machine from the hardware up. The runs and reports described here are the ones I ran and wrote, as part of the team's entry. No competition placement is recorded in my files, so I am not claiming one.

```stat
4.315 | TFLOP/s on CPU LINPACK (91.8% of measured-clock peak)
461 | GB/s memory bandwidth, up from 165 after finding a fault
249 | GB/s GPU-to-GPU AllReduce (78% of NVLink)
5.43e-7 | error in the fluid-dynamics convergence study, 156× below baseline
```

## The machine

| Part | What it is |
|---|---|
| CPUs | 2 × Intel Xeon Gold 6548Y+ (Emerald Rapids), 32 cores each, 64 cores total, in two NUMA domains |
| Memory | 1 TB DDR5-5200, 8 channels per socket, 665.6 GB/s theoretical |
| GPUs | 2 × NVIDIA H100 NVL (94 GB each), joined by an NVLink bridge with 12 links (318.7 GB/s each way), both attached to socket 0 |
| Software | Ubuntu 24.04, NVIDIA driver 595 with CUDA 13.2, digest-pinned Intel oneAPI and NVIDIA HPC-Benchmarks containers |

Clocks and power were left at stock, as the rules required. That matters: under LINPACK the cores averaged **2.30 GHz**, not their 2.5 GHz base, and that alone explains about half the gap between the textbook peak and what any team could reach.

The same node also ran my [MIRA reasoning study](/blogs/mira-memory-pressure-reasoning), and the GPU memory profiling in my [VidMaxx camera-control research](/blogs/vidmaxx-lora-camera-control) ran on the same class of H100 NVL machine.

## The memory fault I found before tuning anything

Every cluster-competition guide says to start tuning HPL. I started by measuring each half of the machine on its own, because a node is only as fast as its slowest part, and nothing tells you which part that is unless you test them separately.

STREAM, the standard memory-bandwidth benchmark, showed socket 0 reading its own memory at **229.5 GB/s** and socket 1 at only **82.8 GB/s**: 36% of its twin, on identical memory modules, with no hardware errors logged. Cross-socket tests confirmed that socket 1's memory itself was slow. Tuning on top of that would have meant optimizing around a fault. I documented it and reported it to the organizers, who advised a reboot. Afterwards both sockets read about 232 GB/s and the full node went from **165 to 461 GB/s**.

The final STREAM Triad result, **460.8 GB/s**, is 99.2% of the two sockets' individual bandwidth added together. In other words, it is limited by the memory itself, not by anything left to tune. It is 69% of the DDR5 theoretical figure, which is typical for real hardware.

## Tuning, one variable at a time

**HPL** (the LINPACK benchmark behind the Top500 list) solves a huge dense system of linear equations and reports floating-point speed. The rule I used was simple: change one setting, run, keep it only if it helps, and stop a direction when gains fall below about 1%.

The biggest single gain was not an HPL setting at all. About 800 GB of operating-system file cache had filled socket 1's memory, and HPL stalled while the kernel reclaimed it. One run was marked invalid. Without root access, I asked the kernel to drop the cache for my own files only (`posix_fadvise` with `DONTNEED`), which freed 270 GB on that socket and gave **+7.4%**. After that came block size, process grid and broadcast algorithm. The final result was **4.315 TFLOP/s**, best of three validated runs with 1.13% spread: 84.3% of the base-clock peak and **91.8% of the peak at the clock actually measured under load**.

**NCCL** is NVIDIA's library for moving data between GPUs. Out of the box, AllGather moved 197 GB/s over a link rated at 318.7. Pinning to the right socket did nothing. Raising NCCL's channel count from 16 to its cap of 64 lifted AllGather by **24.6%** and ReduceScatter by **28.8%**. AllReduce finished at **249.24 GB/s**, 78.2% of the NVLink rate, with 0.06% spread across three runs. I did not explain the last 21% to the rated link speed, and the report says so.

Every final run passed its correctness check (HPL residual, STREAM validation, zero wrong values in NCCL), and all output was archived unedited. The written report was worth 61% of this phase's score, so explaining *why* each number landed where it did mattered as much as the numbers.

## Application: a real fluid-dynamics code

The second phase used **MFC** (Multi-component Flow Code), an open-source, GPU-accelerated solver for compressible flow. The first task was to simulate Mach 0.5 flow past the MFC logo on a 4000 × 2000 grid across both H100s: 21,350 time steps to t = 12.

![Spanwise vorticity of Mach 0.5 flow past the MFC logo: shear layers roll up and shed vortices downstream](/projects/hpc/mfc-vorticity.jpg)
*From our MFC report. Red and blue are opposite spins; the logo sheds a vortex street downstream.*

**Scaling.** On CPUs, the same 200³ problem went from 15.4 s per step on one rank to 0.622 s on 32 ranks, a **24.8× speedup**. Going to 64 ranks barely helped (0.605 s), most likely because the ranks start competing for memory bandwidth; that is the same wall STREAM measured. Weak scaling held 96% efficiency up to 32 ranks. On GPUs, one H100 handled 320³ cells at 0.217 s per step, and two gave only 1.19×, because halo data was staged through host memory in the competition configuration.

**Placement matters more than people expect.** On the largest CPU run, simply binding each MPI rank to its own core cut the time per step from **4.31 to 2.94 seconds (−32%)**.

**Convergence study.** The third task asked for the most accurate solution we could produce. I compared three shock-capturing schemes at a small grid first (TENO beat WENO-Z and the provided mapped-WENO), and found that a higher-order variant was 13% more accurate but 1.9× slower per step. So I spent the GPU hours on resolution instead. Doubling the grid from 64³ to 512³ (134 million cells, 3.64 hours on both H100s) brought the error down to **5.43 × 10⁻⁷, about 156 times lower than the provided baseline**. The measured order of convergence settled near 2, which matches the theoretical limit for this class of multi-dimensional finite-volume methods.

![L1 density error falling with grid resolution from 64 to 512 cells per side, with reference slopes for orders 2, 3 and 5](/projects/hpc/mfc-convergence.jpg)

Before committing hours of GPU time, I predicted each run's length from short probe runs. With measured step times, the predictions landed within 7% of the real wall-clock time, which is what let me decide *not* to attempt a 576³ run (estimated 5.3 hours) and keep time for packaging the submission.

**Tuning outside the submission.** In a separate tuning campaign before the competition runs, a profile with Nsight Systems showed that two kernels (WENO reconstruction at 40% and the HLLC Riemann solver at 37%) dominated GPU time, with halo exchange under 1%. Capping registers per thread and enabling GPU-direct MPI cut MFC's grind time by **25%** on its 3D performance test, with all 887 regression tests still passing. Those changes were not used in the submitted runs, which followed the competition's configuration.

## After the competition: three questions about how benchmarks mislead

With the node still available, I ran three studies of my own between November 24 and 30, each with its own repository, tests and report.

### P1: does a more accurate AI guess make science faster?

Iterative solvers converge faster from a good starting guess, and neural networks (here Fourier neural operators) can supply one. The usual way to judge such a network is prediction accuracy and inference speed. I asked whether those metrics actually pick the guess that makes the **whole solve** fastest, on a GPU solver for 2D Poisson problems with Jacobi and multigrid preconditioners.

At batch size 1 they do. At batch size 32 the ranking **reverses**: the most accurate method (network plus a coarse multigrid cycle) becomes the slowest, at 0.81× the speed of starting from zero. Accuracy still predicts iteration savings perfectly well. What changes is the cost. Batching cuts the solver's cost per problem 17 to 27 times, but the network's inference only 1.8 times, so inference grows from 2% to 22% of the total and eats the savings.

![Kendall rank correlation of guess accuracy with iterations stays near 0.9, while its correlation with total time falls from about +0.57 at batch 1 to about −0.57 at batch 32](/projects/hpc/p1-ranking-reversal.jpg)
*Accuracy ranks iterations correctly at every batch size. It ranks total time correctly only at batch 1.*

![Per-problem time split into solve time and guess-building time, for a zero guess and the network guess, at batch 1 and batch 32](/projects/hpc/p1-time-breakdown.jpg)

Recording the network's GPU work as a CUDA graph cut its inference from 2.06 to 0.65 ms (3.2×), which is what makes it win at batch 1 at all. I also checked that weaker results on large grids came from undertraining, not the method: a properly trained 512-grid model recovered most of the iteration savings.

### P2: what happens when the simulation calls the model

Many "AI for science" setups have simulations call a neural surrogate as they run. Serving systems are usually load-tested with random, independent (Poisson) arrivals. I ran 64 fluid simulations as separate processes, each calling a shared pretrained surrogate (the PDEBench Burgers model, which I first checked reproduces its paper's accuracy within 12%), and recorded the real request stream.

Real simulation traffic was **35 times burstier than Poisson**: simulations started from similar conditions all hit the same physics events, and so call the model at the same moments. Load-testing with Poisson arrivals would have **understated the 99th-percentile wait by 8 to 15 times** at moderate load.

![p99 queue wait for recorded traffic against Poisson, Gamma, Hawkes and shuffled arrival models](/projects/hpc/p2-tail-wait.jpg)

The design decision that matters most is batching. Serving requests one at a time, the surrogate stops paying off once each call is about 4 to 16 times more expensive, and drops to 0.35× of physics-only speed at 32×. Batching whatever has queued holds it at **1.5 to 1.7×** across the whole range.

![Speedup over physics-only against surrogate cost, for batched, one-at-a-time and overlapped serving, with similar and varied starting conditions](/projects/hpc/p2-speedup-vs-cost.jpg)

### P3: how fast can one node serve open LLMs

I built a benchmark harness for vLLM and SGLang covering quantization, KV-cache formats, tensor versus data parallelism and speculative decoding, and launched a 102-job campaign. Then access to the node ended before the results were copied off. The only numbers that survived are single, unrepeated runs taken while another job shared the GPU, so I treat them as preliminary: a 27-billion-parameter model in **FP8 decoded at about 87 tokens per second for a single user against 56 in BF16**, and reached about 2,600 tokens per second per GPU at 256 concurrent users. The harness exists, and the study is unfinished.

## How benchmarks lie, and the fixes

Half of performance engineering is finding out which of your own numbers are wrong. These are the ones I caught in my own work, all disclosed in the reports:

- **Block-timing drift.** An apparent 2× penalty for one method in P1 was entirely the machine drifting during the block of runs in which that method happened to be timed. Interleaving methods in shuffled order made it disappear.
- **A thread-pool bug.** In P2, the parent process kept PyTorch's default pool of about 130 threads, which sat spinning and stole cores from the 64 simulation processes. An earlier headline of 1.54× at the highest cost would really have been about 1.0×. I fixed it, rejected three rounds of results and reran them.
- **Clock drift.** Under sustained load the CPUs averaged about 1.8 GHz and dipped to 0.9 GHz without any thermal reason. Baselines measured *between* cases, not once at the start, absorbed it.
- **Neighbours.** A 1.75× "speedup" on large grids turned out to be another job slowing the baseline; a quiet rerun gave 0.96 to 1.02×. During the MFC campaign, another user's job made runs up to 19 times slower.

## What I can now do on a machine I have never seen

1. **Validate before tuning.** Measure each socket, each GPU and each link alone; the fault you find first saves every hour that follows.
2. **Know the real peak.** Derive it by hand (cores × clock × operations per cycle, channels × transfer rate × 8 bytes, links × link rate), then correct it with the clock you actually measure under load.
3. **Find the bottleneck by profile, not by guess**: memory bandwidth for STREAM and wide MFC CPU runs, sustained clock for HPL, two kernels for MFC on GPUs, launch overhead for small-batch GPU solves.
4. **Make the end-to-end number the one that counts.** Faster inference and better accuracy do not add up to faster science until they are measured together.

## Stack

Intel oneAPI (MKL LINPACK, Intel MPI), STREAM 5.10, nccl-tests with NCCL 2.29, MFC with the NVIDIA HPC SDK (OpenACC) and Open MPI, Nsight Systems, PyTorch with CUDA graphs and `torch.compile`, neuraloperator, vLLM and SGLang, Slurm, Docker, Python with pytest and CI.

References for the timing method: T. Mytkowicz et al., "Producing Wrong Data Without Doing Anything Obviously Wrong!", ASPLOS 2009; T. Kalibera and R. Jones, "Rigorous Benchmarking in Reasonable Time", ISMM 2013. Convergence-order limit: X. Zhang, Y. Zhang and C.-W. Shu, *Journal of Computational Physics*, 2011.
