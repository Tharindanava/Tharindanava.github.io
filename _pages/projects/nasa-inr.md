---
title: "NASA-INR"
heading: "NASA-INR: Sharper neural representations by breaking activation symmetry"
tagline: "A new activation function that helps small neural networks capture fine image detail by breaking a hidden symmetry, reaching the quality of much larger models at a fraction of the cost."
layout: project
slug: nasa-inr
permalink: /projects/nasa-inr/
---

{% include figure.html style="photo" src="/images/projects/nasa-inr/01a_hero_banner_detail_zoom.jpg" alt="A photo of a vintage aircraft with a red box around the painted ‘Shooter’ lettering, followed by three zoomed views: the original, a blurry SIREN reconstruction, and a sharp NASA reconstruction." caption="Detail recovered by a standard sine-based network (SIREN) and by NASA, at the same network size and training budget. Numbers show whole-image PSNR (higher is better)." %}

**NASA** (Non-linear Adaptive Spectrally-spanning Activation) is a new activation function for implicit neural representations. By breaking the symmetry that limits standard activations and adding a learnable frequency “knob”, it captures fine detail at the level of the best methods we tested, with about a third of the parameters and far shorter training.

<div class="stat-grid" markdown="0">
<div class="stat"><span class="stat-value">~6 dB</span><span class="stat-label">higher PSNR than SIREN of the same size (about 4× less error)</span></div>
<div class="stat"><span class="stat-value">⅓</span><span class="stat-label">of COSMO-INR’s parameters, at on-par image quality</span></div>
<div class="stat"><span class="stat-value">10–16×</span><span class="stat-label">less training time than COSMO-INR</span></div>
</div>

## What is this project?

An **implicit neural representation** (INR) stores a signal, such as a photograph, inside a small neural network. Instead of keeping a grid of pixels, the network learns a function: give it a location (x, y) and it returns the colour at that point. This makes INRs compact and resolution-free. You can ask for the colour *between* pixels, enlarge an image, or fill in missing regions.

The catch is that these networks naturally learn smooth, slowly varying content first and struggle with fine detail such as text, texture and sharp edges. A key reason lies in the network’s **activation functions**, the small non-linear steps inside every layer that shape what the network can express. This project designs a new activation function, **NASA**, that helps INRs capture fine detail efficiently.

{% include figure.html src="/images/projects/nasa-inr/02_what_is_an_INR.png" alt="Diagram: a photo of two parrots with one point circled, an arrow to a box labelled (x, y), a small neural network, and an output box labelled colour (r, g, b) next to a red colour swatch." caption="An implicit neural representation: a small neural network that maps a location in the image to the colour at that location." %}

## The problem: symmetry

You can think of an activation function as a recipe made from a fixed set of **building blocks**, ranging from very smooth to very detailed. Earlier work, COSMO-INR (ICLR 2026), showed that the activations most INRs rely on, such as the sine wave, are **symmetric**, and a symmetric function can only use every other building block. Half of the available ingredients are never used, which limits how much detail the network can express.

COSMO-INR solved this with complex numbers and a separate, pretrained helper network. It works well, but it makes the model larger and much slower to train.

{% include figure.html src="/images/projects/nasa-inr/03_symmetry_problem.png" alt="Two line plots and two bar charts. The symmetric sine wave’s bar chart has only blue bars at odd positions and empty dashed slots at even positions; the symmetry-broken wave’s bar chart has both blue and orange striped bars." caption="Left: a symmetric activation (a sine wave) uses only every other building block; the dashed slots stay empty. Right: once the symmetry is broken, both kinds of building blocks are used. (Simplified, low-frequency illustration.)" %}

## Our idea: NASA

**NASA** takes a simpler route. It gently reshapes the activation so that its two halves no longer mirror each other, using ordinary real numbers with no complex arithmetic and no helper network. With the symmetry broken, both kinds of building blocks become available.

NASA also has a small learnable **“knob”** that slides the band of frequencies the activation responds to, from smooth variation towards fine detail. The knob is learned during training together with the rest of the network, so the model tunes itself to the content of each image while adding only a handful of extra parameters.

## Results: sharper detail

We evaluated NASA on fitting 24 standard test photographs (the Kodak set) and on three image-restoration tasks, comparing it against six recent methods (SIREN, FINER, COSMO-INR, VI3NR, FLAIR and CAFE) under the same training budget.

- **Sharper detail.** Compared with a standard sine-based network of the same size (SIREN), NASA recovers visibly finer detail such as lettering, skin texture and roof tiles. On average its error is about four times smaller (about 6 dB higher PSNR).
- **Top-tier quality.** On image fitting, NASA is on par with the strongest methods we tested: within about 0.2 dB of COSMO-INR, and with the highest structural similarity (SSIM) of all methods.
- **A fraction of the cost.** It gets there with about one third of COSMO-INR’s parameters and roughly 10–16× less training time, using about the same GPU memory as a plain SIREN network.
- **Image restoration.** NASA gave the best results in our super-resolution (2×, 4× and 6×) and inpainting tests. Denoising remains an open challenge: there it is competitive, but not the best.

{% include figure.html style="photo" src="/images/projects/nasa-inr/01b_detail_comparison_grid.jpg" alt="A grid of three rows (an aircraft’s painted lettering, face paint on a child’s cheek, a tiled roof). Each row shows the full photo, the original zoomed region, and zoomed reconstructions by SIREN, FINER and NASA; NASA’s are the sharpest." caption="Zoomed regions from three Kodak test images, reconstructed by SIREN, FINER and NASA (all the same network size and training budget). Numbers show whole-image PSNR (higher is better)." %}

## Results: quality vs. cost

{% include figure.html src="/images/projects/nasa-inr/05_quality_vs_cost.png" alt="Scatter chart of quality against training time: the two blue NASA points sit at the top-left (high quality, short training), next to CAFE, while COSMO is similarly high but far to the right (slow). A bar chart on the right shows NASA with 265 thousand parameters versus 767 thousand for COSMO." caption="Average image-fitting quality on the 24 Kodak images versus training time (left) and model size (right). NASA (blue) reaches the top quality group while staying as small and fast as the simplest baselines. Preliminary, single-run results." %}

## Results: image restoration

Because an INR is a continuous function, the same idea can rebuild images from incomplete information: enlarging an image to a higher resolution (**super-resolution**), or filling in an image from only half of its pixels (**inpainting**). In both tasks NASA produced the most faithful reconstructions among the methods we compared.

{% include figure.html style="photo" src="/images/projects/nasa-inr/06_super_resolution_x4.jpg" alt="A grid of ten butterfly images: the high-resolution original, the low-resolution input, and eight reconstructions by different methods, each with a zoomed inset of the wing pattern. NASA’s two variants have the highest scores." caption="Super-resolution: rebuilding a 2040 × 1356 photo from a version four times smaller. Insets zoom into the butterfly’s wing; numbers show PSNR (higher is better)." %}

{% include figure.html style="photo" src="/images/projects/nasa-inr/07_inpainting.jpg" alt="A grid of ten images of a carved Celtic spiral knot: the original, a speckled input with half of the pixels missing, and eight reconstructions, each with a zoomed inset. NASA’s two variants have the highest scores." caption="Inpainting: reconstructing a Celtic-knot carving when only half of the pixels are observed (black pixels in the input are missing)." %}

## Builds on: COSMO-INR

This project builds on **COSMO-INR: Complex Sinusoidal Modulation for Implicit Neural Representations** (ICLR 2026), which first identified how activation symmetry limits INRs and addressed it with complex-valued activations. Paper: [arxiv.org/abs/2505.11640](https://arxiv.org/abs/2505.11640).

{% include figure.html src="/images/projects/nasa-inr/prior_work_COSMO-INR_architecture.png" alt="Block diagram of the COSMO-INR model: a multilayer network with raised-cosine activations whose parameters are set by a separate prior-knowledge embedder network." caption="COSMO-INR architecture (prior work, published at ICLR 2026). NASA does not need the separate helper network shown here." credit="Figure: COSMO-INR authors." %}

## What’s next

We are exploring how each layer of the network should be tuned to different frequencies, and how these ideas carry over to other kinds of signals beyond images.

<div class="section-card project-facts">

### Status

Paper under review. Code and full details will be released after publication.

### Tools & methods

Python · PyTorch · NumPy · Matplotlib · GPU experiments (NVIDIA RTX 6000 Ada) · config-driven, reproducible experiment pipelines · image-quality evaluation (PSNR, SSIM) · comparison against six recent INR methods

### Mini glossary

- **Activation function:** the small non-linear step inside each layer of a neural network that decides what shapes it can build.
- **PSNR:** a standard score of how close a reconstruction is to the original image, in decibels (dB). Higher is better; +3 dB roughly halves the error.
- **SSIM:** a score from 0 to 1 of how well the image’s structure (edges, textures) is preserved. Higher is better.
- **Super-resolution:** rebuilding a sharp, larger image from a smaller one.
- **Inpainting:** filling in missing parts of an image.
- **Denoising:** removing grain or noise from an image.

</div>
