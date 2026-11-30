---
title: "RSS: Rotation Source Separation"
heading: "RSS: Rotation Source Separation"
tagline: "Untangling the separate rotations hidden inside a misaligned motion sensor’s readings."
layout: project
slug: rss
permalink: /projects/rss/
---

{% include figure.html src="/images/projects/rss/01_concept_rotations_and_tilted_sensor.png" alt="3D sketch of a box-shaped limb with three coloured, dashed rotation axes and a small dark sensor whose three axes point in different, tilted directions." caption="A body segment turns about three axes at once (coloured dashed lines). The motion sensor is strapped on at an unknown angle, so its own axes (dark arrows) do not line up with any of them." %}

Motion sensors strapped to a body or a robot are almost never lined up with the axes the body actually moves about, so every reading is a tangle of several motions at once. **RSS** (Rotation Source Separation) is a method, currently under peer review, that aims to separate that tangle back into the individual rotations using only the sensor’s own data.

## The problem

When you take a step, your hip does several things at once: it bends forward, swings slightly outward and twists. A small motion sensor (an inertial measurement unit, or IMU) strapped to your thigh feels all of it, but it measures rotation about its own three axes, and those axes are almost never lined up with the hip’s natural axes of movement. Every reading the sensor produces is therefore a mixture of the motions we actually care about.

The same thing happens on a robot arm, where several joints move together, and on machines with several rotating parts. Today this is usually handled with careful sensor placement or special calibration movements. These take time and still leave errors, especially for small motions such as hip rotation or ankle movement, which get swamped by the larger ones.

## Our approach

RSS aims to recover the individual rotations directly from the mixed sensor signals, with no calibration movements and no extra sensors. It builds on the idea of blind source separation, the family of techniques that can pick out individual voices from a recording of a crowded room, and adapts it to the way rotations combine in 3D.

So far, RSS has been evaluated in computer simulations, in robot-arm experiments with a single tilted sensor on the gripper, and in an early walking test with one participant. The detailed method and quantitative results, including comparisons with standard separation methods, will be shared once the paper has completed peer review.

## The wearable platform

RSS grew out of hands-on work with wearable motion sensors. **Orbix** is a wearable platform for full-body motion collection with 20+ IMUs, with live sensor monitoring from a desktop app. It has been used to record arm movements, walking on stairs and different terrains, and high-dynamic sports movements. Related publications on wearable sensing are listed below.

## Where it could be used

- Wearable gait analysis and rehabilitation monitoring outside the lab
- Sports biomechanics and injury-risk screening, where small hip and knee rotations matter
- Prosthetics and assistive devices
- Robotics: checking the motion of several joints from one sensor on the end effector
- Machinery with several rotating parts

## Limitations and next steps

- RSS currently assumes the hidden rotations are roughly independent of each other. In simulations, its accuracy fell steadily as the rotations were made more alike, so motions that move in lockstep will need a different separation criterion. This is a direction of ongoing work.
- The sensor’s tilt is assumed to stay fixed during a recording.
- The walking test involved a single participant. Synchronized optical measurements of that participant were not available, so the comparison was with typical healthy walking from a public dataset rather than with the participant’s own true joint angles. Larger studies with synchronized optical motion capture are the natural next step.

<div class="section-card project-facts">

### Status

Paper under review at *IEEE Transactions on Instrumentation and Measurement*.

### Team and acknowledgements

**Tharinda Navarathne**, Sachintha Adhikari, Nadeera Meghapathirana, Roshan Godaliyadda and Parakrama Ekanayake. Department of Electrical and Electronic Engineering and the Multidisciplinary AI Research Center (MARC), University of Peradeniya, Sri Lanka; Farbe Technologies (Pvt.) Ltd.

Human walking data were collected with approval from the Ethics Review Committee of the Faculty of Engineering, University of Peradeniya (ERC/FoE/2025/001), with the participant’s informed consent. The healthy-walking reference comes from the public dataset by Fukuchi, Fukuchi and Duarte (PeerJ, 2018).

### Related work on wearable sensing

- T. Samarasekera, P. Rathnayaka, S. Adhikari, **T. Navarathne**, M. Pandukabhaya, R. Godaliyadda, P. Ekanayake, C. Senanayake, V. Herath and A. Ratnayake, “A Synchronized Multi-IMU Wearable System for Tracking of Joint-Angles in Sports Motion Analysis With Reference-Based Validation and Dynamic Task Characterization,” arXiv:2607.26027, 2026. [arXiv](https://arxiv.org/abs/2607.26027)
- M. S. Kulathunge, **T. Navarathne**, N. Meghapathirana, K. K. M. De Alwis, M. Rikas, R. Godaliyadda and M. P. Ekanayake, “Gait Coordination Analysis with Hilbert Transform Across Terrain Conditions Using IMU Wearable Technology,” *2026 Moratuwa Engineering Research Conference (MERCon)*. [IEEE Xplore](https://ieeexplore.ieee.org/abstract/document/11691545) · [PDF]({{ '/papers/kulathunge2026gait.pdf' | relative_url }})

### Tags

Wearable sensing · IMU · Motion capture · Gait analysis · Signal processing · Blind source separation · Robotics

</div>
