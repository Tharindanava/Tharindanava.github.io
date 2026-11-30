---
title: "Home"
layout: homelay
permalink: /
---

<h1 class="home-hero">{{ site.name }}</h1>
<p class="home-hero-sub">{{ site.title }} · {{ site.institution }}</p>

<div class="chip-container" markdown="0">
<a href="{{ '/projects/tea-growth/' | relative_url }}" class="chip">Computer Vision for Agriculture</a>
<a href="{{ '/projects/nasa-inr/' | relative_url }}" class="chip">Implicit Neural Representations</a>
<a href="{{ '/projects/foveated-vision/' | relative_url }}" class="chip">Computational Imaging</a>
<a href="{{ '/projects/rss/' | relative_url }}" class="chip">Wearable Sensing</a>
<a href="{{ '/projects/tank-cascade/' | relative_url }}" class="chip">Hydrological Modelling</a>
</div>

I am an electrical and electronic engineer from Sri Lanka, working where sensing meets machine learning: turning cameras, motion sensors and simulations into reliable measurements of the physical world. I work with Farbe Technologies and the Department of Electrical and Electronic Engineering at the University of Peradeniya.

<div class="callout callout-success" markdown="0">
<div class="callout-title">{% include icon.html name="award" class="callout-icon" %} SLEMA Gold Award 2026</div>
<p>Our research on continuous growth monitoring of Ceylon tea under solar panels won 1st place in the Sri Lanka Energy Managers Association’s Most Outstanding Undergraduate Energy Research awards. <a href="{{ '/projects/tea-growth/' | relative_url }}">Read about the project &rarr;</a></p>
</div>

## Projects

<div class="project-grid project-grid-compact" markdown="0">
{% assign featured = site.data.projects | where: "featured", true %}{% for p in featured %}{% include project-card.html p=p %}{% endfor %}
</div>

<p><a href="{{ '/projects/' | relative_url }}">All projects &rarr;</a></p>

{% capture selected %}{% bibliography --query @*[selected=true] %}{% endcapture %}
{% if selected contains "pub-entry" %}
## Selected publications

<div class="section-card selected-pubs" markdown="0">
{{ selected }}
<p style="margin: var(--space-4) 0 0;"><a href="{{ '/publications' | relative_url }}">All publications &rarr;</a></p>
</div>
{% endif %}

## About me

I graduated with a B.Sc. Eng. (Hons) in Electrical and Electronic Engineering from the University of Peradeniya in 2025. My recent work spans continuous growth monitoring of Ceylon tea in an agrivoltaic plantation, a new activation function for implicit neural representations, camera systems that read only the pixels that matter, a physical simulator of Sri Lanka’s ancient tank cascades, and methods that untangle the rotations hidden in wearable motion-sensor data.

I enjoy projects that go all the way from hardware in the field to models and results: wiring sensors under solar panels, collecting data from wearables, and building the machine-learning and signal-processing pipelines that make sense of it. More on the [About]({{ '/about/' | relative_url }}) page.
