---
kind: research
title: "MIRA: Does Memory Pressure Change How Hard a Model Should Think?"
date: "2026-11-27"
author: Saurav Rijal
summary: "Reasoning models can run several attempts in parallel and vote. I built a sealed benchmark to test whether that still pays when the GPU's memory bandwidth is under attack: 768 groups on an H100, a CUDA stressor that cut decode speed by 78%, and a primary result I am not allowed to claim."
tags:
  - research
  - llm
  - inference
  - benchmarking
  - hpc
  - gpu
featured: true
coverImage: "/projects/mira/north-star.jpg"
visuals:
  - type: bars
    after: "Step one: build a way to starve the GPU"
    title: "Single-stream decode speed under memory-bandwidth pressure (H100 NVL)"
    unit: "tok/s"
    max: 300
    caption: "Phi-4-mini-reasoning, Q4_K_M, llama.cpp. The stressor is a device-to-device copy kernel running on the same GPU for a fraction of every 20 ms window."
    data:
      - { label: "P0 · no stressor", value: 281.7, display: "281.7" }
      - { label: "P1 · stressor 25% of the time", value: 201.2, display: "201.2", note: "Stressor moving about 675 GB/s." }
      - { label: "P2 · stressor 50% of the time", value: 134.7, display: "134.7", note: "Least stable level: it shifted 21.5% between calibration passes." }
      - { label: "P3 · stressor always on", value: 62.7, display: "62.7", note: "A 78% drop. Stressor moving about 2,032 GB/s." }
  - type: bars
    after: "Does voting actually help"
    title: "Accuracy from majority voting over more attempts (48 tasks, offline)"
    unit: ""
    max: 1
    caption: "Plurality vote over independently sampled answers. Each step up doubles the tokens spent."
    data:
      - { label: "1 attempt · 11.5k tokens", value: 0.544, display: "0.544" }
      - { label: "2 attempts · 23k tokens", value: 0.568, display: "0.568", note: "+0.023, interval crosses zero." }
      - { label: "4 attempts · 46k tokens", value: 0.635, display: "0.635", note: "+0.091 (95% CI 0.031 to 0.159)." }
      - { label: "8 attempts · 92k tokens", value: 0.708, display: "0.708", note: "+0.164 (95% CI 0.089 to 0.247), but not significant under a strict-majority rule." }
  - type: bars
    after: "Parallel is not free"
    title: "Decode speed per attempt as more attempts share the GPU"
    unit: "tok/s"
    max: 300
    caption: "Idle H100, no stressor. Each attempt slows down; the GPU as a whole produces more tokens (about 880 tok/s at 8)."
    data:
      - { label: "1 attempt", value: 284.9, display: "284.9" }
      - { label: "2 attempts", value: 249, display: "249" }
      - { label: "4 attempts", value: 167, display: "167" }
      - { label: "8 attempts", value: 117, display: "117" }
  - type: tabs
    after: "How I kept myself honest"
    title: "The guardrails, and what each one caught"
    tabs:
      - label: "Predeclaration"
        points:
          - "Every analysis rule (vote rule, deadlines, pressure levels, sample size, the one primary test, the bootstrap seed) was committed to git before its data existed."
          - "One analysis script refuses to run until its plan is committed. It refused once, as designed."
      - label: "Sealed report"
        points:
          - "The final report refuses to run unless all 768 groups exist exactly once, and prints only a path and a hash."
          - "Accuracy stayed unread until every block had passed a structural audit that prints no outcomes."
      - label: "Blinding"
        points:
          - "126 reasoning traces were hand-labelled healthy, repetitive or degenerate with the condition hidden behind hashed IDs."
          - "A leak scanner found one real broken blind. It is disclosed, not buried."
      - label: "Fail closed"
        points:
          - "Ambiguous answers, wrong GPU, wrong binary: the step aborts instead of guessing."
          - "A real machine swap mid-project tripped the GPU check on its own."
      - label: "Retractions"
        points:
          - "Wrong claims are corrected in place, not deleted: a 75%/70% accuracy figure was retracted for selection bias, and a warmup explanation was corrected."
pull:
  after: "The answer: not proven"
  text: "A null result you designed to be able to find is worth more than a positive one you could not have avoided."
---

# MIRA: Does Memory Pressure Change How Hard a Model Should Think?

Reasoning models have a dial most people never see. You can ask a model once, or you can ask it eight times in parallel and take a majority vote. More attempts usually means more right answers. It also means eight times the GPU memory traffic.

On a real server, memory is never quiet. Other jobs share the GPU, other requests share the memory bus, and token generation is limited by memory bandwidth far more than by raw compute. So I wanted to know:

> **When a GPU's memory bandwidth is under pressure, is it still worth running more reasoning attempts in parallel? Does the best number of attempts change?**

That is MIRA (Memory-Informed Reasoning Adaptation). The long-term idea was a runtime that watches memory headroom and picks how many attempts to run on the fly. Before building that, the question had to be answered with evidence. This article is about answering it, and about the answer turning out to be "not proven".

```stat
768 | sealed evaluation groups
−78% | decode speed under full pressure
+0.164 | accuracy from 8-way voting (at 8× the tokens)
H100 NVL | the only platform in the final results
141 | commits over 11 weeks
```

![MIRA's planned dataflow: tasks, strategies, inference engine, hardware, a memory-pressure harness, telemetry, an adaptive policy and outcomes](/projects/mira/north-star.jpg)
*The plan as I drew it in September. The final study ran on an H100, not the A100 shown here, and the adaptive policy box was never built.*

## The setup, in one paragraph

The model is **Phi-4-mini-reasoning** (3.8 billion parameters), compressed to about 4 bits (Q4_K_M, 2.44 GB) and served by **llama.cpp** with eight parallel slots. The problems are competition math with exact answers: a frozen pool of 48 problems drawn by a seeded, stratified script from **AIME 2022 to 2024 and MATH-500**, so nothing was hand-picked. Every answer is graded by one deterministic grader. The final runs used one GPU of a dual **NVIDIA H100 NVL** node, shared with other users and scheduled through Slurm: the node our team used for SCC Connect, the remote track of the SC26 Student Cluster Competition. The machine itself is profiled in my [HPC benchmarking write-up](/blogs/hpc-benchmarking-scc).

## Step one: build a way to starve the GPU

You cannot study memory pressure without a reliable way to create it. I wrote a small CUDA program, `membw.cu`, that copies between two 4 GiB buffers on the same GPU, on and off inside every 20 ms window. Run it 25% of the time and you get pressure level P1, 50% gives P2, and always on gives P3. It logs the bandwidth it actually achieves every second, so "pressure" is a measured quantity rather than a label.

It works almost too well. With the stressor always on, single-stream generation drops from **281.7 to 62.7 tokens per second**, a 78% loss, on one of the fastest GPUs you can rent.

One honest caveat: P2 is the least reproducible level. It moved 21.5% between two calibration passes while the others moved under 1.5%, and I never found out why. Results at P2 are weaker evidence than the rest.

## Things the benchmark taught me before it produced a single result

Most of a benchmark's value is in the mistakes it catches before the real run. These were mine.

**Cold servers lie.** The very first request to a fresh server processed its prompt **5.1 times slower** than later ones. I first blamed the number of warm-up requests. The real lever was the warm-up's *length*: one warm-up of 64 tokens removed the effect, three warm-ups of 16 did not. The fix is now frozen into the protocol.

**Caches lie too.** With llama.cpp's prompt cache on, a repeated prompt reused 61 of 62 tokens and prefill looked 3.6 times faster than it was. Caching is off for every measured request, and the run checks it.

**The flag you launch with costs memory.** Just raising the context size at launch reserved up to 3.9 GB of GPU memory before a single token was generated. So "context length" had to be treated as an experimental condition, never as a launch setting.

**"Hard" problems were long problems.** On an early pool, at an 8,192-token cap, every answer the model *finished* was correct. The difficulty ladder from easy MATH problems to hard AIME problems was really a length ladder: the median finished answer grew about ten times, from 1,383 tokens to 14,551. So the final runs allow up to 49,152 generated tokens, about 1.6 times the longest genuine answer I had observed.

**Randomness alone does not create diversity.** Voting only helps if attempts disagree. My first temperature test failed its own diversity check, with only 2 of 11 problems ever producing different answers. Running a branch study on that would have produced a null result manufactured by the instrument. A second, predeclared selection on the H100 settled on temperature 0.6.

**Wrong answers scatter.** In a five-seed study, no problem had two wrong attempts agree on the same wrong value, and on 7 of 12 problems no attempt was right at all. Voting cannot recover an answer that never appears.

## Does voting actually help

Before involving pressure, I measured voting on its own: eight independent attempts on each of the 48 problems, then majority votes over the first 1, 2, 4 and 8.

It helps, with a price tag. Accuracy climbs from **0.544 to 0.708** with eight attempts, a gain whose 95% confidence interval (0.089 to 0.247) stays clear of zero. But eight attempts cost eight times the tokens, so accuracy per thousand tokens falls about six times.

It is also fragile. If you require a strict majority instead of the most common answer, the eight-way gain shrinks to +0.018 and is no longer significant. Many small groups end in ties, and the gains at two and four attempts depend mostly on how ties are broken. That sensitivity is exactly why the vote rule was fixed in writing before the real run.

## Parallel is not free

Running attempts in parallel shares one GPU, so each one slows down: about **285 tokens per second alone, 249 with two, 167 with four and 117 with eight**. The GPU as a whole produces more, about 880 tokens per second at eight, but each attempt finishes later.

That matters because the evaluation scores *correct by a deadline*. The deadlines were taken from the baseline itself: the 50th, 75th and 90th percentiles of how long a single correct attempt took, rounded to **11, 32 and 54 seconds**. At the shortest deadline, eight parallel attempts lose to one: 7 versus 13 correct out of 48 with no pressure.

## The main experiment

The final evaluation crossed every problem with every combination: 48 problems × 4 widths (1, 2, 4, 8 attempts) × 4 pressure levels = **768 groups**, each run exactly once. Each pressure level ran as its own block on a fresh server, in a randomized order, on the same binary, the same GPU and the same commit, and only after a script confirmed the GPU was idle. The analysis was fixed before any of it ran:

- **One primary test.** Does going from 1 to 8 attempts help *more* under full pressure (P3) than under none (P0), counting answers correct within 32 seconds?
- **One statistic.** A paired bootstrap over the 48 problems, 10,000 resamples, with a seed written down in advance.
- **One rule.** If the 95% interval includes zero, no claim.

## The answer: not proven

The primary contrast came out at **+0.083**, with a 95% interval of **[0.000, 0.1875]**. The lower bound sits exactly on zero. By the rule I wrote before seeing the data, MIRA does not claim that memory pressure changes the value of wider reasoning.

The direction is interesting. Under full pressure, eight attempts got 14 of 48 right within 32 seconds against 11 for one attempt, while with no pressure the order was reversed. At the 11-second deadline the same contrast is +0.125 with an interval clear of zero. But that deadline was not the one I committed to, so it stays labelled exploratory. Picking the deadline that worked after the fact is precisely the move the predeclaration exists to prevent.

I think that is the most useful thing in the project. A null result you designed to be able to find is worth more than a positive one you could not have avoided.

![A hypothesized phase map: the best number of attempts by memory headroom and context pressure, marked as schematic and not measured](/projects/mira/phase-map-hypothesis.jpg)
*What I hoped to map in September, drawn before any data. The study measured one slice of it: natural prompt lengths, four bandwidth-pressure levels, one GPU.*

## How I kept myself honest

The rigor was not decoration. Each guardrail exists because something went wrong without it.

![Scope lock: the core claims, the validation work and the stretch goals, kept out of the paper on purpose](/projects/mira/scope-lock.jpg)
*The scope lock. Quantization comparisons and larger models were kept out on purpose so the core question could be answered properly.*

## What is not done, plainly

- **The adaptive controller was never built.** MIRA today is a measurement study and a test bed, not a runtime that adapts.
- **One GPU.** The plan named an A100 as the main platform with consumer GPUs and a Mac for validation. A rented A100 changed hardware three times during development and much of its raw data went with it, a university cluster never had a free slot, and the final results are a single H100 on a shared node.
- **Context length was never varied.** The 2K/8K/16K arm of the design did not run.
- **The grader's held-out validation was reset** after a parser change and was not rebuilt to the 99% bar the blueprint asked for, although an earlier batch agreed 42 of 42.
- **P2 is unstable**, as described above.

## What I would carry into any benchmark now

1. Measure the instrument before measuring the system: warm-up, caching, launch flags and telemetry overhead (0.12% here) each changed the numbers.
2. Decide the single question, the statistic and the stopping rule before the data exists, and make the tooling enforce it.
3. Deadlines turn throughput into user-facing value. Aggregate tokens per second can rise while every user waits longer.
4. Report the null. Disclose the broken blind. Keep the retractions where people can see them.

## Stack

Python, llama.cpp (CUDA 12.9 for the H100), Phi-4-mini-reasoning Q4_K_M, a custom CUDA bandwidth stressor, NVML telemetry, Slurm, a paired-bootstrap analysis, about 12,700 lines of harness code with 189 tests. Datasets: AIME 2022 to 2024 and MATH-500 from Hugging Face.

Related: the H100 machine and the cluster habits behind this study are in [Benchmarking on a shared GPU cluster](/blogs/hpc-benchmarking-scc). The same habit of measuring before claiming runs through [my VidMaxx camera-control research](/blogs/vidmaxx-lora-camera-control).
