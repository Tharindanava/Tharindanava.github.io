---
title: "Foveated Vision"
heading: "Foveated Vision"
tagline: "Smart cameras that read only the pixels that matter."
layout: project
slug: foveated-vision
permalink: /projects/foveated-vision/
---

{% include figure.html src="/images/projects/foveated-vision/concept_illustration.svg" alt="A stylised scene of hills and a building drawn with large, blurry pixels everywhere except inside one circle, where the building’s sign and windows are drawn with fine pixels." caption="The idea in one picture: a cheap, low-resolution view of the whole scene, with full resolution spent only where it is most useful. (Concept illustration, not output from the system.)" %}

## Overview

Modern image sensors can capture far more detail than a device can afford to read out, move and process on every frame. Drones, robots, wearables and smart cameras all run into this limit. Our eyes solve a similar problem: only a small central region, the fovea, sees sharply, and we point it where it matters.

Foveated Vision explores the same idea for cameras. A low-resolution view of the whole scene runs all the time, and only a small part of the sensor is read at full resolution on each frame. The two are then combined into a sharper picture of the whole scene. The central research question is how to decide where the limited high-resolution budget should go.

## The challenge

- Reading every pixel of a high-resolution sensor on every frame costs bandwidth, power and time.
- Low-resolution video is cheap, but it loses fine detail such as text, texture and edges.
- Deciding, frame after frame, which parts of a changing scene deserve full resolution is the hard part.

## Potential applications

- Drones and mobile robots that need fine detail but have limited bandwidth and power
- Battery-powered and wearable cameras
- Smart cameras that process video on the device (edge AI)
- Tasks that depend on fine detail, such as reading text or spotting small objects

<div class="section-card project-facts">

### Status and next steps

Foveated Vision is an ongoing research project. Work so far has been carried out in simulation built on real video, not on camera hardware. Planned next steps include tests with a real sensor that can read selected regions and efficient real-time versions for edge devices. A paper describing the method is in preparation; technical details and results will be shared with it.

### Tools

Python · PyTorch · NumPy · OpenCV · FFmpeg · Matplotlib

### Methods

Computational imaging · camera simulation on real video · deep learning

</div>
