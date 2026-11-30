---
title: "NASA-INR"
heading: "NASA-INR: Activation functions for efficient neural representations"
tagline: "A new activation function that helps compact neural networks capture fine image detail, reaching the quality of much larger models at a fraction of the cost."
layout: project
slug: nasa-inr
permalink: /projects/nasa-inr/
---

{% include figure.html style="photo" src="/images/projects/nasa-inr/01a_hero_banner_detail_zoom.jpg" alt="A photo of a vintage aircraft with a red box around the painted ‘Shooter’ lettering, followed by three zoomed views: the original, a blurry SIREN reconstruction, and a sharp NASA reconstruction." caption="Detail recovered by a standard sine-based network (SIREN) and by NASA, at the same network size and training budget. Numbers show whole-image PSNR (higher is better)." %}

**NASA** is a new activation function for implicit neural representations. It captures fine detail at the level of the best methods we tested, with about a third of the parameters and far shorter training.

<div class="stat-grid" markdown="0">
<div class="stat"><span class="stat-value">~6 dB</span><span class="stat-label">higher PSNR than SIREN of the same size (about 4× less error)</span></div>
<div class="stat"><span class="stat-value">⅓</span><span class="stat-label">of COSMO-INR’s parameters, at on-par image quality</span></div>
<div class="stat"><span class="stat-value">10–16×</span><span class="stat-label">less training time than COSMO-INR</span></div>
</div>

## What is this project?

An **implicit neural representation** (INR) stores a signal, such as a photograph, inside a small neural network. Instead of keeping a grid of pixels, the network learns a function: give it a location (x, y) and it returns the colour at that point. This makes INRs compact and resolution-free. You can ask for the colour *between* pixels, enlarge an image, or fill in missing regions.

{% include figure.html src="/images/projects/nasa-inr/02_what_is_an_INR.png" alt="Diagram: a photo of two parrots with one point circled, an arrow to a box labelled (x, y), a small neural network, and an output box labelled colour (r, g, b) next to a red colour swatch." caption="An implicit neural representation: a small neural network that maps a location in the image to the colour at that location." %}

The catch is that these networks naturally learn smooth, slowly varying content first and struggle with fine detail such as text, texture and sharp edges. A key reason lies in the network’s **activation functions**, the small non-linear steps inside every layer that shape what the network can express. This project develops a new activation function, **NASA**, that helps small networks capture fine detail while keeping them compact and quick to train.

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

## Potential applications

INRs are used wherever a signal is better described as a continuous function than as a fixed grid of samples. Better activation functions could benefit, for example:

- compact storage of images and other signals;
- image restoration, such as super-resolution and inpainting;
- representing other kinds of signals beyond images.

## Related published work

For background on how activation functions shape what INRs can represent, see **COSMO-INR: Complex Sinusoidal Modulation for Implicit Neural Representations** (ICLR 2026): [arxiv.org/abs/2505.11640](https://arxiv.org/abs/2505.11640).

<div class="section-card project-facts">

### Status

Paper under review. Technical details of the method and code will be shared after the review process.

### Tools

Python · PyTorch · NumPy · Matplotlib · image-quality evaluation (PSNR, SSIM) · comparison against six recent INR methods

### Mini glossary

- **Activation function:** the small non-linear step inside each layer of a neural network that decides what shapes it can build.
- **Implicit neural representation (INR):** a neural network that stores a signal as a continuous function of position.
- **PSNR:** a standard score of how close a reconstruction is to the original image, in decibels (dB). Higher is better; +3 dB roughly halves the error.
- **SSIM:** a score from 0 to 1 of how well the image’s structure (edges, textures) is preserved. Higher is better.
- **Super-resolution:** rebuilding a sharp, larger image from a smaller one.
- **Inpainting:** filling in missing parts of an image.
- **Denoising:** removing grain or noise from an image.

</div>
