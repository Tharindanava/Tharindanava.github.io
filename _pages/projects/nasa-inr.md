---
title: "NASA-INR"
heading: "NASA-INR: Activation functions for efficient neural representations"
tagline: "Research into activation functions that help compact neural networks represent fine image detail efficiently."
layout: project
slug: nasa-inr
permalink: /projects/nasa-inr/
---

{% include figure.html src="/images/projects/nasa-inr/02_what_is_an_INR.png" alt="Diagram: a photo of two parrots with one point circled, an arrow to a box labelled (x, y), a small neural network, and an output box labelled colour (r, g, b) next to a red colour swatch." caption="An implicit neural representation: a small neural network that maps a location in the image to the colour at that location." %}

## What is this project?

An **implicit neural representation** (INR) stores a signal, such as a photograph, inside a small neural network. Instead of keeping a grid of pixels, the network learns a function: give it a location (x, y) and it returns the colour at that point. This makes INRs compact and resolution-free. You can ask for the colour *between* pixels, enlarge an image, or fill in missing regions.

The catch is that these networks naturally learn smooth, slowly varying content first and struggle with fine detail such as text, texture and sharp edges. A key reason lies in the network’s **activation functions**, the small non-linear steps inside every layer that shape what the network can express.

This project develops a new activation function for INRs. The goal is to help small networks capture fine detail while keeping them compact and quick to train.

## Potential applications

INRs are used wherever a signal is better described as a continuous function than as a fixed grid of samples. Better activation functions could benefit, for example:

- compact storage of images and other signals;
- image restoration, such as **super-resolution** (rebuilding a sharp, larger image from a smaller one) and **inpainting** (filling in missing parts of an image);
- representing other kinds of signals beyond images.

## Related published work

For background on how activation functions shape what INRs can represent, see **COSMO-INR: Complex Sinusoidal Modulation for Implicit Neural Representations** (ICLR 2026): [arxiv.org/abs/2505.11640](https://arxiv.org/abs/2505.11640).

<div class="section-card project-facts">

### Status

Paper under review. Technical details, results and code will be shared after the review process.

### Tools

Python · PyTorch · NumPy · Matplotlib · image-quality evaluation (PSNR, SSIM)

### Mini glossary

- **Activation function:** the small non-linear step inside each layer of a neural network that decides what shapes it can build.
- **Implicit neural representation (INR):** a neural network that stores a signal as a continuous function of position.
- **PSNR:** a standard score of how close a reconstruction is to the original image, in decibels (dB). Higher is better.
- **SSIM:** a score from 0 to 1 of how well the image’s structure (edges, textures) is preserved. Higher is better.

</div>
