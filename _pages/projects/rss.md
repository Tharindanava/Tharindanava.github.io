---
title: "RSS: Rotation Source Separation"
heading: "RSS: Rotation Source Separation"
tagline: "Untangling the separate rotations hidden inside a misaligned motion sensor’s readings."
layout: project
slug: rss
permalink: /projects/rss/
---

{% include video.html loop=true src="/images/projects/rss/03_rss_in_action.mp4" poster="/images/projects/rss/03_rss_in_action_poster.png" label="Animation: a 3D body rotating on the left; on the right, three mixed gray sensor signals and three coloured recovered signals that closely follow the gray true rotations." caption="Simulated example. As the body turns about three axes, the tilted sensor records a tangled mix (top right). RSS separates it into the three original rotations (bottom right, gray = true rotation)." %}

Motion sensors strapped to a body or a robot are almost never lined up with the axes the body actually moves about, so every reading is a tangle of several motions at once. **RSS** is a new method that separates that tangle back into the individual rotations, using nothing but the sensor’s own data.

<div class="stat-grid" markdown="0">
<div class="stat"><span class="stat-value">0.89</span><span class="stat-label">average match with the true rotation in 200 simulated cases (standard methods: 0.66 to 0.69)</span></div>
<div class="stat"><span class="stat-value">8.5°</span><span class="stat-label">average error in the same simulations (standard methods: 22° to 25°)</span></div>
<div class="stat"><span class="stat-value">0.81</span><span class="stat-label">average match across 65 robot-arm trials, one tilted sensor, three moving joints</span></div>
<div class="stat"><span class="stat-value">0.73 → 0.85</span><span class="stat-label">agreement with a healthy walking pattern, without vs with RSS (one participant)</span></div>
</div>

<p class="project-note">“Match” is the correlation between the recovered and the true motion: 1.0 means the same shape.</p>

## The problem

When you take a step, your hip does several things at once: it bends forward, swings slightly outward and twists. A small motion sensor (an inertial measurement unit, or IMU) strapped to your thigh feels all of it, but it measures rotation about its own three axes, and those axes are almost never lined up with the hip’s natural axes of movement. Every reading the sensor produces is therefore a mixture of the motions we actually care about.

The same thing happens on a robot arm, where several joints move together, and on machines with several rotating parts. Today this is usually handled with careful sensor placement or special calibration movements. These take time and still leave errors, especially for small motions such as hip rotation or ankle movement, which get swamped by the larger ones.

{% include figure.html src="/images/projects/rss/01_concept_rotations_and_tilted_sensor.png" alt="3D sketch of a box-shaped limb with three coloured, dashed rotation axes and a small dark sensor whose three axes point in different, tilted directions." caption="A body segment turns about three axes at once (coloured dashed lines). The motion sensor is strapped on at an unknown angle, so its own axes (dark arrows) do not line up with any of them." %}

## Our approach

RSS (Rotation Source Separation) recovers the individual rotations directly from the mixed sensor signals, with no calibration movements and no extra sensors. It builds on the idea of blind source separation, the family of techniques that can pick out individual voices from a recording of a crowded room, and adapts it to motion in 3D.

The key observation is simple: the mismatch between the sensor and the body is itself just one fixed 3D rotation, a tilt that can be described by three angles. RSS searches for the tilt that, once undone, leaves three rotation signals that are as unrelated to one another as possible. Because the method respects how 3D rotations really combine, it cannot produce physically impossible answers. General-purpose separation tools have no such safeguard, and that is where they tend to go wrong.

## How it works

1. **Record.** The sensor’s rotation readings are turned into three angle signals, one per sensor axis. Each one is a tangled mix of the real motions.
2. **Untangle.** RSS treats the sensor’s unknown tilt as a single 3D rotation and searches for the tilt that makes the recovered motions independent of each other.
3. **Read out.** Undoing that tilt gives one clean signal for each underlying rotation, for example hip flexion, hip adduction and hip rotation.

{% include figure.html src="/images/projects/rss/02_how_rss_works.png" alt="Three-step diagram: mixed sensor signals, an RSS box with the steps model the tilt, search and undo, and three separated signals that match the true rotations." caption="How RSS works: (1) the tilted sensor records a mix of all three rotations; (2) RSS finds the tilt that makes the recovered rotations independent and undoes it; (3) the result is one clean signal per rotation. Simulated, typical example." %}

## Results: simulations

We built 200 test cases covering four kinds of motion: rhythmic (like walking), vibration-like, speeding up, and start-stop (like a robot). In each case three rotations were viewed through a sensor tilted at a random angle. RSS recovered the hidden rotations with an average match of 0.89 with the truth (1.0 = perfect), compared with 0.66 to 0.69 for four widely used separation methods (PCA, ICA, FastICA and SOBI). Its average error was 8.5°, against 22° to 25° for the other methods. On average, RSS came out ahead for every kind of motion.

{% include figure.html src="/images/projects/rss/04_simulation_results.png" alt="Dot chart. For each motion type and overall, a blue RSS dot sits near 0.9 correlation and 6 to 11 degrees error, while gray dots for four standard methods sit between 0.56 and 0.76 and between 14 and 43 degrees." caption="Across 200 simulated cases and four kinds of motion, RSS (blue) recovers the hidden rotations far more accurately than four standard separation methods (gray): a higher match with the truth (left) and a lower error (right)." %}

## Results: robot arm

We fixed an IMU at a deliberately awkward angle on the gripper of a Quanser QArm robot arm, then moved its base, elbow and wrist joints at the same time while the robot’s own joint encoders recorded the true angles. Using only the tilted sensor, RSS recovered the three joint motions with an average match of 0.81 across all 65 trials. On the 30 trials reported in the paper (the 30 where RSS matched best), RSS reached 0.96, while the four standard methods reached 0.65 to 0.67 on the same trials.

{% include figure.html src="/images/projects/rss/05_robot_arm_example.png" alt="Three stacked time plots (base, elbow, wrist) over 30 seconds comparing measured joint angle, RSS and a standard method; RSS follows the shape of the measured angle, with some constant offset." caption="Robot-arm test: the base, elbow and wrist joints move together while one tilted IMU rides on the gripper. RSS (blue) follows the measured joint angles (gray) much more closely than a standard method (dotted). Example trial; curves are shown as recovered, with no offset correction." %}

## Results: walking study

To test RSS in a real wearable system, one participant walked with IMUs worn on the pelvis, thighs, shanks and feet. We turned the sensor data into hip, knee and ankle angles with OpenSim, an open-source musculoskeletal modelling tool. We then compared the shape of each angle over a stride with a reference: the average of 42 healthy adults recorded with optical motion capture in a public dataset.

Adding RSS raised the overall agreement from 0.73 (drift filtering alone) to 0.85. The biggest gains were in hip rotation (0.24 to 0.64) and ankle dorsiflexion (0.67 to 0.86), the small motions that sensor misalignment usually hides. Knee flexion stayed about the same (0.92 to 0.91), although the peak knee bend during the swing phase came out smaller than the reference.

{% include figure.html src="/images/projects/rss/06_gait_agreement.png" alt="Dot chart of correlation for five joint angles and overall, for no processing, drift filtering only and drift filtering plus RSS; RSS is highest for every joint except the knee, where all three are 0.91 to 0.92." caption="Walking study, one participant: how closely each joint angle matches typical healthy walking. Adding RSS (blue) helps most for hip rotation and the ankle, and lifts the overall score from 0.73 to 0.85." %}

{% include figure.html src="/images/projects/rss/07_gait_joint_angles.png" alt="Ten small plots of hip, knee and ankle angles across the gait cycle; the bottom row (with RSS) follows the gray reference band more closely than the top row." caption="Joint angles over one stride (left leg), before (top) and after (bottom) adding RSS, against the healthy reference (gray band). RSS removes the large ankle offset and recovers the hip-rotation pattern; the knee’s peak bend comes out smaller." %}

This is an early, single-participant feasibility test. Synchronized optical measurements of the participant were not available, so the comparison is with typical healthy walking rather than with this person’s own true joint angles. The reference was also used to choose the direction (sign) of each recovered rotation.

## The wearable platform

RSS grew out of hands-on work with wearable motion sensors. **Orbix** is a wearable platform for full-body motion collection with 20+ IMUs: live sensor monitoring from a desktop app, and recordings of arm movements, walking on stairs and different terrains, and high-dynamic sports movements.

{% include video.html src="/images/projects/rss/orbix_demo.mp4" poster="/images/projects/rss/orbix_demo_poster.jpg" label="Orbix wearable motion-capture platform demo" caption="Orbix: full-body motion collection with 20+ IMUs, from live sensor monitoring to data collection during everyday and sports movements." %}

## Where it could be used

- Wearable gait analysis and rehabilitation monitoring outside the lab
- Sports biomechanics and injury-risk screening, where small hip and knee rotations matter
- Prosthetics and assistive devices
- Robotics: checking the motion of several joints from one sensor on the end effector
- Machinery with several rotating parts

## Limitations and next steps

- RSS currently assumes the hidden rotations are roughly independent of each other. In simulations where the rotations were made more and more alike, its accuracy fell steadily (average match from about 0.89 down to 0.65 at the most extreme setting). Motions that move in lockstep will need a different separation criterion, which is a direction of ongoing work.
- The sensor’s tilt is assumed to stay fixed during a recording.
- The walking results come from one participant. Larger studies with synchronized optical motion capture are the natural next step.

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
