---
kind: research
title: "Teaching a Video Model to Hold a Style and Follow a Camera: Ten Days of LoRA Experiments"
date: "2026-10-11"
author: Saurav Rijal
summary: "VidMaxx's shots kept melting and ignoring camera directions. I spent ten days finding out why, training small LoRA adapters for a 22-billion-parameter open video model, and testing them under rules I wrote down first. Orbit-following went from 2 of 24 clips to 24 of 24. Two of my favourite pilot findings did not survive the replication."
tags:
  - research
  - video-generation
  - lora
  - diffusion
  - evaluation
  - gpu
featured: true
coverImage: "/projects/vidmaxx-lora/x1-followed.jpg"
visuals:
  - type: pipeline
    kind: "Research arc"
    after: "Ten days, five questions"
    title: "How one production bug became two papers"
    caption: "Each step was decided by the result of the one before it. Dates are October 2026."
    stages:
      - name: "Diagnose"
        tag: "Oct 2 · 53 runs"
        desc: "Why do shots melt? Not the model, not the camera, not the length: inconsistent keyframes."
      - name: "Style"
        tag: "Oct 2 to 4 · LoRA"
        desc: "How much data and training does a small adapter need to push the model into hand-drawn animation, and what does it cost in motion?"
      - name: "Measure"
        tag: "Oct 4 to 5 · 324 renders"
        desc: "Before training for camera control, check whether camera, framing and style can be measured at all. Most metrics failed."
      - name: "Camera"
        tag: "Oct 6 to 8 · C0, C1, C2"
        desc: "Train camera adapters on about 100 synthetic Blender renders with exact labels, in three recipes."
      - name: "Replicate"
        tag: "Oct 11 · 288 clips"
        desc: "Re-test at scale under rules written first. The big effects held; the pilot's two surprises did not."
      - name: "Ship"
        tag: "Oct 11 · product"
        desc: "The best camera adapter went into VidMaxx: 9 of 9 moves followed on the production keyframes."
  - type: bars
    after: "Experiment two: does a small adapter learn a style"
    title: "Share of test videos a CLIP probe classifies as hand-drawn animation"
    unit: "%"
    max: 100
    caption: "72 test videos per condition. Stock LTX scored 0 of 72. Rank-32 LoRA, strength 0.75 unless noted."
    data:
      - { label: "852 clips · 2k steps", value: 47, display: "47%" }
      - { label: "1,704 clips · 2k steps", value: 61, display: "61%" }
      - { label: "3,408 clips · 2k steps", value: 85, display: "85%" }
      - { label: "3,408 clips · 4k steps", value: 96, display: "96%" }
      - { label: "3,408 clips · 6k steps · strength 0.60", value: 100, display: "100%", note: "72 of 72. The frozen model." }
  - type: tabs
    after: "Experiment four: three ways to tell a model where the camera goes"
    title: "Three camera adapters, one frozen video model"
    caption: "All rank 32, all trained only on synthetic Blender renders of free (CC0) assets, with horizontal flips that swap the direction words."
    tabs:
      - label: "C0 · caption"
        points:
          - "The move is written into the caption as numbers: direction, distance, angle."
          - "108 renders, 216 samples, 1,500 steps."
          - "Pilot: truck improved from 3 to 6 of 12; orbit did not improve at all, and 6 of 8 orbit-like clips went the wrong way."
      - label: "C1 · warped guide"
        points:
          - "The keyframe is re-projected along the desired camera path using estimated depth, and fed in as a reference video the adapter learns to read."
          - "108 renders, 216 samples, 1,500 steps."
          - "Pilot: truck 0 to 12 of 12, orbit 1 to 10 of 12, and spurious motion on static shots fell from 6 of 12 to 0."
      - label: "C2 · filled guide"
        points:
          - "Same idea with the guide's holes filled in, more kinds of move and more training."
          - "252 renders, 504 samples, 2,500 steps."
          - "This is the one that shipped into VidMaxx."
  - type: bars
    after: "Experiment five: the replication that changed the paper"
    title: "Orbit-left clips that actually orbited left, out of 24"
    unit: ""
    max: 24
    caption: "Pre-specified 288-clip study, scored by a pose estimator validated on renders with exact labels."
    data:
      - { label: "Stock LTX", value: 2, display: "2 / 24" }
      - { label: "C0 · caption", value: 22, display: "22 / 24", note: "Exact sign test vs stock: 20 to 0, Holm-corrected p < 0.001." }
      - { label: "C1 · warped guide", value: 24, display: "24 / 24", note: "22 to 0 vs stock. Not significantly better than C0 (p = 0.50)." }
      - { label: "C2 · filled guide", value: 24, display: "24 / 24" }
pull:
  after: "Experiment five: the replication that changed the paper"
  text: "I had written down, before generating a single clip, what I would do if the pilot did not replicate. So I did that."
---

# Teaching a Video Model to Hold a Style and Follow a Camera: Ten Days of LoRA Experiments

[VidMaxx](/blogs/videomaxx-agentic-video-pipeline) is my pipeline that turns a topic into a finished, narrated video. Its visual shots come from **LTX**, an open video-generation model from Lightricks with 22 billion parameters. In production it had two stubborn problems. Shots sometimes *melted*: faces and bodies dissolved into one another mid-clip. And the model ignored camera directions. You could write "the camera orbits left around the palace" in the prompt, and it would orbit right, push in, or not move at all.

This is the story of the ten days in October 2026 I spent on those two problems. It covers what I tried, the numbers, the tools that turned out to be broken, and the two findings I liked most that did not survive being tested properly. It produced two independent papers (listed at the end) and one adapter that now runs inside VidMaxx.

```stat
2 → 24 | orbit clips followed out of 24, stock vs adapter
~100 | synthetic Blender renders to train a camera adapter
0 / 9 | style-metric validation checks passed
288 | clips in the pre-specified replication
2 | independent papers
```

## Ten days, five questions

I worked to one rule throughout: **write down the question, the measurement and the pass/fail rule before generating any data**, and commit them to git. Generative video is noisy enough that, without that rule, you can find almost any result you want by looking at enough clips.

Everything ran on **NVIDIA H100 NVL GPUs via NVIDIA LaunchPad**: LTX 2.5 DEV in bf16, generating 81-frame clips at 832×480 and 24 fps, 30 denoising steps, through the official pipeline.

## Experiment one: why shots melt

My first guess was that the model simply breaks down on long or complicated shots. So I designed a test that could prove me wrong: 25 runs across three different generation pipelines, text-only versus image-started generation, start-and-end keyframes, and lengths of 49 to 121 frames. Then 28 more runs built to look like real production, at 1280×704, up to 217 frames, with two people in the shot and real camera moves.

The model was not the problem. Neither were length, the horizon or camera motion. **The melting came from the keyframes.** VidMaxx pinned a start frame and an end frame that were generated independently, and when the two disagreed about who was in the shot, the model crossfaded between them. An independent end keyframe produced a ghosted crossfade in 6 of 6 production-like runs, on every pipeline. Keyframes derived from one another stayed clean all the way to 217 frames.

![Stock LTX with an independently generated end keyframe: the two students fade through each other and become different people](/projects/vidmaxx-lora/ghost-strip.jpg)
*Eight frames from a 217-frame stock-model clip. The start and end keyframes disagree, so the model dissolves one pair of people into another.*

![Stock LTX with keyframes edited from the same image: the same push-in stays clean](/projects/vidmaxx-lora/clean-strip.jpg)
*Same model, same length, consistent keyframes. No melting.*

That finding changed the plan. A style adapter would not fix melting, so it should not be sold as a drift fix. It also paid off immediately in production: dropping the end-frame identity pins raised VidMaxx's shot pass rate from 14% to 31%.

The same runs doubled as a hardware profile. VidMaxx's own diffusers-based path used about 50% more GPU memory than the official pipeline: 60 to 67 GB against 41 to 43 GB, and 82.9 GB against 47.2 GB at 217 frames. That kind of measurement is what my [HPC benchmarking write-up](/blogs/hpc-benchmarking-scc) is about.

## Experiment two: does a small adapter learn a style

VidMaxx's films look better with a consistent hand-drawn look than with LTX's default photorealism. The standard tool for that is a **LoRA (low-rank adaptation)**: instead of retraining all 22 billion parameters, you freeze the model and train a small add-on, here about 100 million parameters attached to the video attention layers. A dial called *strength* controls how much of the add-on is applied when generating.

**Data.** I started from the Sakugabooru2025 collection of hand-drawn animation: 17,185 cut clips, curated to 4,581, filtered by a vision-language model to 3,955, and passed through a second scene-cut check to 3,409 (3,408 were used in training). Captions describe *content only* (who, what, where) and never the style, so the adapter has to learn the style from the pixels.

**First adapter (A0).** Rank 32, learning rate 1e-4, 2,000 steps: 3,695 seconds of training at a peak of 55.4 GB of GPU memory. A CLIP probe that classifies frames as anime or not rated stock output at 0.006 and A0 at 0.976.

**The motion worry.** Four early videos suggested the adapter made people walk in place, and a careless reading would have launched a costly retrain. Instead I built a fixed **locomotion benchmark**: 6 actions × 3 framings × 4 seeds × 3 conditions, 216 videos, with the scoring rubric written before any were generated. My own blinded visual calls turned out to be biased: I credited 11 stock (photoreal) videos that a measured tracker rejected, against 2 and 1 for the adapters. So measured subject displacement became the primary outcome, and on it there was no detectable loss (46% stock, 52% A0). The retrain was cancelled.

**Dose-response.** Then the real question: how much data and training does a style need? I trained on a quarter, half and all of the clips, then for longer, and swept the strength dial. Every axis moved in the same direction: more distinct clips, more steps and higher strength all raised the anime rate, and repeating a smaller set twice did not substitute for more distinct clips.

![Four panels: anime rate against distinct clips, training steps and strength, and tracked locomotion success for each condition](/projects/vidmaxx-lora/style-rates.jpg)
*From the style paper. (a) to (c): the share classified as anime rises with data, steps and strength. (d): tracked locomotion success does not fall. Error bars are 95% intervals.*

The model I froze was 6,000 steps at strength 0.60: **72 of 72** test videos classified as hand-drawn, against 0 of 72 for stock, with tracked locomotion success of 54% against stock's 46%. The final pick between close candidates used a blinded quality comparison scored by an automated vision-language rater, and VBench's automatic quality metrics stayed within their margins on four of five dimensions.

Here is what that looks like. Each comparison below uses the **same prompt and the same seed** for stock LTX and for the frozen adapter. Nothing else changed.

![Same prompt and seed: stock LTX renders a photoreal woman walking up stone stairs; the adapter renders the same climb as hand-drawn animation](/projects/vidmaxx-lora/anime-stairs.gif)
*"A person climbs a flight of stairs." Left: stock. Right: the adapter. The climb survives the change of style.*

![Four frames each: a photoreal schoolgirl walking toward the camera, and the adapter's hand-drawn version of the same shot](/projects/vidmaxx-lora/anime-walk.jpg)
*Walking toward the camera, close framing. Top: stock. Bottom: adapter, frames 0, 26, 53 and 80.*

![Four frames each: a photoreal delivery cyclist on a street, and the adapter's hand-drawn cyclist riding past a storefront](/projects/vidmaxx-lora/anime-bicycle.jpg)
*Riding a bicycle. The adapter repaints the whole scene, background included, not just the character.*

The adapter was trained for research. Its weights are not released.

## Experiment three: can you even measure this

The style result had a hole in it. "A CLIP probe says it looks anime" is not the same as "the adapter does better than typing 'anime style' into the prompt". And my next goal, camera control, needed a way to read the camera path out of a generated video automatically. So before training anything else, I tested the measuring instruments.

I rendered **324 Blender clips with exact camera labels**: 3 scenes × 12 camera paths × 3 amplitudes × 3 visual styles, using free (CC0) assets from Poly Haven. Because the true camera path of a render is known exactly, every measurement tool can be graded against the truth.

![Scoreboard of the measurement gates: two pass, six fail, one open, one not run, one paused](/projects/vidmaxx-lora/phase0-scoreboard.jpg)
*The measurement scoreboard on October 5. Most of the instruments I planned to rely on failed.*

What the renders showed:

- **VGGT**, a 2025 3D-vision model that estimates camera poses directly from frames, read translation, orbit and combined moves 100% correctly on a held-out scene and rotation 81% of the time, with identical results across 24 of 24 repeats. Zoom failed (7 of 9), so zoom was excluded from every later study.
- **COLMAP** (via pycolmap), the classical structure-from-motion tool, could not read pure rotation, flipped its answer across random seeds on 8 of 42 clips, and got *worse* when given the true focal length: 27 accurate and 56 confidently wrong out of 90, against 39 and 25 when left to estimate it.
- **The framing tracker** I had built failed its held-out bar on cartoon styles (65%) and close-ups (60%).
- **All three style metrics failed all three checks**: repeatable across seeds, rising with adapter strength, and unchanged when only the camera changes. Changing nothing but the random seed moved a style score as much as a camera instruction did.

![pycolmap's accuracy falls when it is given the true focal length](/projects/vidmaxx-lora/pycolmap-focal.jpg)

![A 3 by 3 grid of failed checks: none of the three style metrics passed repeatability, dose-response or camera invariance](/projects/vidmaxx-lora/style-metrics-fail.jpg)
*Zero of nine. A plain style sentence in the prompt also reached most of the adapter's score on the best of these metrics.*

One more surprise came from a small blinded pilot I rated myself: when the *first frame* is already drawn in the target style, the style adapter added no visible style at all (36 of 36 comparisons tied). Once the keyframe carries the look, the base model holds it.

This was the most useful day of the project. It killed the plan to optimize a style metric, removed zoom, pan and tilt from the camera study, and made VGGT the single, validated judge of camera direction.

## The literature, before the training

Before training camera adapters I audited nine papers in full, with page-level notes on what each one actually showed: CameraCtrl, MotionCtrl, CamI2V, LiON-LoRA, RealCam-I2V and RealCam-Vid, CamTrol, CameraDiff and the LTX-Video report. Two conclusions shaped the work. Combining a style adapter with a camera adapter is already prior art, so that would not be my contribution. What was missing was a **cheap, honest measurement** of whether small adapters trained on synthetic data can teach an open image-to-video model camera moves on *stylized* keyframes, judged by a pose estimator that has itself been validated.

## Experiment four: three ways to tell a model where the camera goes

First, a baseline. On six stylized keyframes, stock LTX followed "truck right" (slide sideways) in 5 of 12 clips and "orbit left" in 2 of 12, and 6 of 12 clips that were told to stay *static* moved anyway. The failure was real.

The training data was the cheapest thing in the project: **about 100 Blender renders** of simple scenes with exact camera paths, plus horizontal flips that turn "orbit left" into "orbit right". No real footage, no animation and nothing scraped.

![Three frames from a Blender training render: the camera orbits left around a simple figure and props](/projects/vidmaxx-lora/blender-orbit.jpg)
*A training-style render: simple props, a proxy figure, and a camera path known to the millimetre.*

I tried three recipes, each trained on the frozen model.

The caption adapter, **C0**, failed its pre-registered rule. Orbit did not improve, and most orbit-like clips went the *wrong way*. Before believing that, I checked the judges: my own direction calls matched 9 of 9 held-out renders, and VGGT got the sign right on 8 of 8. Both were trustworthy, which made the result look like a real discovery: a caption adapter that learns to orbit but not which way. The warped-guide adapter, **C1**, looked like it fixed exactly that. It was a tidy story with a tidy paper title. Both claims came from 12 clips per move.

## Experiment five: the replication that changed the paper

So I ran the scale study, and I wrote its rules first: 24 keyframes × 3 moves × 4 conditions = **288 clips**, scored by VGGT, exact paired sign tests against stock with Holm correction across 15 comparisons, and a **stop rule**. If the pilot's two claims did not replicate, I would reframe the paper rather than run more experiments looking for them. It took about six hours on two GPUs.

![Fraction of 24 clips that followed truck right, orbit left and dolly in, for stock and the three adapters, with 95% intervals](/projects/vidmaxx-lora/x1-followed.jpg)
*The replication. Stock rarely follows; all three adapters do. The differences between adapters are small.*

The big effect held, and held hard. Orbit-left went from **2 of 24** for stock to **22 to 24 of 24** with any adapter, and truck-right from **7 of 24** to **18 to 20**. Both survive the correction (orbit p < 0.001; truck p = 0.031 to 0.041). Dolly-in improved too, but did not survive correction.

The pilot's two surprises did not hold:

- **The wrong-way caption adapter was a small-sample accident.** At scale, C0 went the wrong way on 1 orbit clip out of 24, not 6 of 8.
- **Guides were not measurably better than captions.** C1 against C0 gave p = 0.69, 0.50 and 0.125 for the three moves, and C2 against C1 gave p = 1.0 everywhere. The study could only have detected a large difference, so the honest wording is "no difference detected", not "no difference".

I had written down, before generating a single clip, what I would do if the pilot did not replicate. So I did that. The paper was reframed as a pre-specified replication, the planned follow-ups designed to rescue the original story were not run, and the working title went in the bin.

## Back to the product

The point of all this was better films. The filled-guide adapter, **C2**, went into VidMaxx as an opt-in camera move for a shot: the adapter performs a 3.375-second camera move from the keyframe, then the normal pipeline continues. On three painterly keyframes from my Zanzibar history film, which were *not* made with the style adapter, it followed **9 of 9** requested moves, with orbits measuring 26.6° to 28.9° of yaw for a requested 30°. Each clip took 135 to 174 seconds. This was an exploratory check of nine clips, not a pre-registered study. In the finished Zanzibar film, 16 of 102 shots use it.

![Orbit left on the Stone Town waterfront keyframe: first, middle and last frame](/projects/vidmaxx-lora/product-palace_orbit_left.jpg)
*Orbit left, start, middle and end of the clip.*

![Truck right along the old fort: first, middle and last frame](/projects/vidmaxx-lora/product-fort_truck_right.jpg)
*Truck right.*

![Dolly in toward the waterfront: first, middle and last frame](/projects/vidmaxx-lora/product-waterfront_dolly_in.jpg)
*Dolly in.*

## What it took to run

- **Training:** a rank-32 LoRA at 2,000 steps took about an hour (3,695 s) at 55.4 GB peak; the 6,000-step run took about three hours.
- **Generation:** about 74 seconds per 81-frame clip with the model resident in memory, and 132 seconds when weights stream from CPU memory.
- **Throughput:** the 288-clip replication ran in about six hours across two GPUs, one job per GPU.
- **Determinism:** VBench reruns matched exactly, the tracker matched on 238 of 238 reruns, and pycolmap only became repeatable with a fixed seed and a single thread.
- **Lesson learned the hard way:** a double-launched job ran out of memory on a shared GPU. Every job since runs detached, with a check that exactly one process owns each GPU.

## The two papers

The study is written up as two independent, single-author papers in IEEE conference format. They are unpublished.

1. **S. Rijal, "Small LoRA Style Adaptation of an Open Video Diffusion Model to 2D Animation: Data, Training, and Motion Cost,"** independent paper, Texas State University, 2026. The dose-response measurements, the fixed-benchmark motion check, and the negative result on style metrics.
2. **S. Rijal, "Small Render-Only LoRAs Teach an Open Video Model Camera Moves on Stylized Keyframes: A Pre-Specified Replication,"** independent paper, Texas State University, 2026. The camera adapters, the render-validated pose judge, and the replication with its stop rule.

## What I would tell someone starting this

1. **Find the real failure first.** The melting turned out to be a keyframe problem, and that saved me from training an adapter to fix something it could not fix.
2. **Validate the ruler before measuring.** Synthetic renders with exact labels are a cheap way to grade every metric you plan to trust. Most of mine failed.
3. **Small, synthetic data can teach a large model a lot.** About a hundred renders of free 3D assets were enough to make a 22-billion-parameter model follow camera moves it otherwise ignores.
4. **Pilots lie at n = 12.** Decide in advance what you will do if they do not replicate.
5. **Write down what your numbers do not show.** "Looks anime to CLIP" is not "better than a prompt", and "no detectable motion loss" is not "no motion loss".

## References

- S. Rijal, "Small LoRA Style Adaptation of an Open Video Diffusion Model to 2D Animation: Data, Training, and Motion Cost," independent paper (unpublished), 2026.
- S. Rijal, "Small Render-Only LoRAs Teach an Open Video Model Camera Moves on Stylized Keyframes: A Pre-Specified Replication," independent paper (unpublished), 2026.
- E. J. Hu et al., "LoRA: Low-Rank Adaptation of Large Language Models," 2021. arXiv:2106.09685
- Y. HaCohen et al., "LTX-Video: Realtime Video Latent Diffusion," 2024. arXiv:2501.00103
- J. Wang, M. Chen, N. Karaev, A. Vedaldi, C. Rupprecht, D. Novotny, "VGGT: Visual Geometry Grounded Transformer," CVPR 2025. arXiv:2503.11651
- H. He et al., "CameraCtrl: Enabling Camera Control for Text-to-Video Generation," 2024. arXiv:2404.02101
- Z. Wang et al., "MotionCtrl: A Unified and Flexible Motion Controller for Video Generation," SIGGRAPH 2024. arXiv:2312.03641
- X. Ren et al., "GEN3C: 3D-Informed World-Consistent Video Generation with Precise Camera Control," CVPR 2025. arXiv:2503.03751
- W. Yu et al., "ViewCrafter: Taming Video Diffusion Models for High-Fidelity Novel View Synthesis," 2024. arXiv:2409.02048
- L. Huang et al., "In-Context LoRA for Diffusion Transformers," 2024. arXiv:2410.23775
- Y. Zhang, C. Cao, C. Yu, J. Zhu, "LiON-LoRA: Rethinking LoRA Fusion to Unify Controllable Spatial and Temporal Generation for Video Diffusion," 2025. arXiv:2507.05678
- C. Hou, Z. Chen, "Training-Free Camera Control for Video Generation," 2024. arXiv:2406.10126
- Z. Huang et al., "VBench: Comprehensive Benchmark Suite for Video Generative Models," 2023. arXiv:2311.17982
- A. Radford et al., "Learning Transferable Visual Models From Natural Language Supervision" (CLIP), 2021. arXiv:2103.00020
- G. Somepalli et al., "Measuring Style Similarity in Diffusion Models," 2024. arXiv:2404.01292
- L. Yang et al., "Depth Anything V2," 2024. arXiv:2406.09414
- J. L. Schönberger, J.-M. Frahm, "Structure-from-Motion Revisited," CVPR 2016.

Related: the heuristics VidMaxx uses to catch bad camera motion without a GPU became [CineLogic](/blogs/cinelogic-cinematography-engine). The same habit of writing the rules before the data drives [MIRA](/blogs/mira-memory-pressure-reasoning).
