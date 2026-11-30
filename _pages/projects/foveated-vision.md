---
title: "Foveated Vision"
heading: "Foveated Vision"
tagline: "Smart cameras that read only the pixels that matter."
layout: project
slug: foveated-vision
permalink: /projects/foveated-vision/
---

## See it in action

{% include video.html loop=true src="/images/projects/foveated-vision/foveated_demo_1280.mp4" webm="/images/projects/foveated-vision/foveated_demo_1280.webm" poster="/images/projects/foveated-vision/foveated_demo_poster.jpg" label="Train demo: low-res input, motion-triggered capture, our output and the reference" caption="A train approaches a fixed camera (real video, simulated capture, shown 5× slower than real time). From left: the low-res input; capture wherever there is motion; our system; and the full high-res reference. Cyan boxes mark the 3 of 48 tiles each method reads in high resolution on that frame. Both methods read about 120 Mbps of raw sensor data, against 973 Mbps for the full frame, yet ours is about 6 dB sharper on average (35.4 vs 29.1 dB) and sharper on 79 of the 81 frames shown." %}

<p class="project-note">Sharpness is measured as PSNR: how close each frame is to the full high-res reference (higher is sharper). Bandwidth is computed from pixel counts, not measured on hardware.</p>

## Overview

Modern image sensors can capture far more detail than a device can afford to read out, move and process on every frame. Drones, robots, wearables and smart cameras all run into this limit. Our eyes solve the same problem: only a small central region, the fovea, sees sharply, and we point it where it matters.

Foveated Vision applies that idea to cameras. A low-resolution view of the whole scene runs all the time, and on each frame the system reads only a few small tiles at full resolution. The key question is which tiles to read. Our answer: pick the tiles where fine detail is missing and where a fresh capture will stay useful for a long time, then keep reusing that detail for as long as it still matches the scene.

In simulations on real 4K video, this recovers 62% of the fine detail missing from the low-res view while reading only one-eighth of the pixels of a full high-resolution camera. With the same budget, the common approach of capturing wherever something moves recovers 23%.

## The challenge

- Reading every pixel of a high-resolution sensor on every frame costs bandwidth, power and time.
- Low-resolution video is cheap, but it loses fine detail such as text, texture and edges.
- A common shortcut is to capture in high resolution only where something moves. It fails in two ways: still detail, like a sign on a wall, never triggers a capture, and fast, chaotic motion triggers captures that are out of date a moment later.

## Key idea

<div class="callout callout-info" markdown="0">
<p>A high-resolution capture is worth more when its detail will stay useful for longer. A sign on a wall stays valid for many frames; a splash of water is out of date almost at once.</p>
</div>

## How it works

1. **Low-res view.** A low-resolution stream of the whole scene runs all the time, with 16× fewer pixels than the full sensor.
2. **Score every tile.** The frame is split into 48 tiles. For each one, the system estimates how much fine detail is missing and how long a fresh capture would stay useful, using only the low-res stream and what it has already captured.
3. **Capture 3 tiles.** Only the 3 highest-scoring tiles, 1/16 of the frame, are read at full resolution.
4. **Rebuild the frame.** Captured detail is kept in memory, moved to follow the scene, and blended into the low-res view for as long as it still matches. In the latest version a small neural network does the blending.

The system never sees the full-resolution video it is rebuilding: every decision uses only what a real camera would have.

{% include figure.html src="/images/projects/foveated-vision/how_it_works.png" alt="Four-step diagram. 1: blurry low-res close-up of a train. 2: the full frame split into 48 tiles, 3 highlighted. 3: only those 3 tiles read in high resolution. 4: the sharp rebuilt close-up. A memory box underneath stores captured detail and feeds it back to steps 2 and 4." caption="How it works: an always-on low-res view, a score for every tile, three high-res captures per frame, and a memory of captured detail that is reused while it still matches the scene." %}

## Results

We tested the system in a simulator built on real video: 108 clips from two public 4K video datasets (UVG and Inter4K), 300 frames each, in grayscale at 1920 × 1056 pixels. The low-res stream is made by shrinking each frame 4× in each direction, and a high-res capture copies the true pixels of the chosen tiles. Every method gets the same budget of 3 of 48 tiles per frame, so the only difference is where it looks.

<div class="stat-grid" markdown="0">
<div class="stat"><span class="stat-value">1/8</span><span class="stat-label">of the pixels a full high-res camera reads (low-res stream + 3 tiles per frame)</span></div>
<div class="stat"><span class="stat-value">62% vs 23%</span><span class="stat-label">of the missing detail recovered: ours vs motion-triggered capture, same budget</span></div>
<div class="stat"><span class="stat-value">108 of 108</span><span class="stat-label">videos where ours is sharper than motion-triggered capture, at every budget tested</span></div>
</div>

{% include figure.html src="/images/projects/foveated-vision/results_same_budget.png" alt="Bar chart: share of missing detail recovered with the same budget. Ours 62%, round-robin 52%, random tiles 45%, motion-triggered 23%." caption="Same budget, different choices of where to look. Our system recovers 62% of the detail missing from the low-res view, against 52% for refreshing tiles in turn, 45% for random tiles and 23% for capturing where there is motion. Mean over 108 videos; 0% means no better than low-res, 100% means identical to full high-res." %}

{% include figure.html src="/images/projects/foveated-vision/results_quality_vs_bandwidth.png" alt="Line chart of sharpness against sensor bandwidth. Our line stays well above the motion-triggered line at every bandwidth from 91 to 304 Mbps." caption="Sharper at every bandwidth. Reading more tiles per frame helps both methods, but ours stays well ahead at every budget tested. With half the high-res budget (3 tiles instead of 6), ours is still sharper than motion-triggered capture on 103 of 108 videos. Median over 108 videos; bandwidth is raw sensor readout computed from pixel counts." %}

{% include figure.html src="/images/projects/foveated-vision/results_every_video.png" alt="Scatter plot with one dot per video: all 108 dots lie above the equal-sharpness line, meaning ours is sharper on every video." caption="Better on every video. Each dot is one video, with both methods on the same budget. Ours is sharper than motion-triggered capture on all 108; the median gain is 3 dB." %}

<p class="project-note">The charts show the core system without the learned blending step; the demo video shows the latest version, which adds it.</p>

## Close-ups

{% include compare.html before="/images/projects/foveated-vision/train_lowres.png" after="/images/projects/foveated-vision/train_ours.png" before_label="Low-res input" after_label="Ours" before_alt="Blurry close-up of a train beside a rock face." after_alt="The same close-up rebuilt with sharp detail on the train, rocks and gravel." caption="Before and after. Drag to compare the low-res input with our output on the same frame of the demo clip, at full resolution." %}

{% include figure.html style="photo" src="/images/projects/foveated-vision/train_before_after.png" alt="Three close-ups of the same train frame: blurry low-res input, our sharp output, and the full high-res reference." caption="The same frame side by side: low-res input, our output and the full high-res reference." %}

{% include figure.html style="photo" src="/images/projects/foveated-vision/static_detail_comparison.png" alt="Four close-ups of a printed block and grass behind a cyclist: blurry low-res input, still-blurry motion-triggered capture, our sharp output, and the high-res reference." caption="Still detail is where motion-triggered capture falls short. Behind a cyclist, a printed block and the grass barely move, so capture-on-motion rarely spends tiles on them and they stay blurred. With the same budget, our system captures them and keeps reusing the detail." %}

<p class="project-note">Video frames on this page come from the public Inter4K dataset.</p>

<div class="section-card project-facts">

### Status and next steps

Foveated Vision is an ongoing research project. All results so far come from simulation on real video, on our development set of clips. Next come a final evaluation on held-out videos, tests with a real sensor that can read selected regions, and efficient real-time versions for edge devices. We also plan to measure task-level benefits, such as reading text or detecting objects. A paper describing the method is in preparation.

### Tools

Python · NumPy · OpenCV (optical flow, image alignment) · PyTorch (reconstruction network, GPU-accelerated simulator) · FFmpeg · Matplotlib

### Methods

Closed-loop camera simulation · motion estimation · scheduling under a budget · neural image reconstruction · paired statistical evaluation

</div>
