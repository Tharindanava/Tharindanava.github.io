---
title: "About"
layout: page
permalink: /about/
---

# About

<div class="section-card">
<div class="pi-card">
<img src="{{ site.photo | prepend: '/images/' | relative_url }}" class="pi-photo" alt="{{ site.name }}" width="160" height="160">
<div>
<h2 class="pi-name">{{ site.name }}</h2>
<p style="font-style: italic; color: var(--text-secondary);">{{ site.title }} · {{ site.institution }}</p>
<div class="pi-links">
{% if site.email %}<a href="mailto:{{ site.email }}" class="icon-link" title="Email ({{ site.email }})" aria-label="Email">{% include icon.html name="envelope" %}</a>{% endif %}
{% if site.email_work %}<a href="mailto:{{ site.email_work }}" class="icon-link" title="Work email ({{ site.email_work }})" aria-label="Work email">{% include icon.html name="envelope" %}</a>{% endif %}
{% if site.links.cv and site.links.cv != "" %}<a href="{{ site.links.cv | prepend: '/' | relative_url }}" class="icon-link" title="CV" aria-label="CV">{% include icon.html name="cv" %}</a>{% endif %}
{% if site.links.google_scholar and site.links.google_scholar != "" %}<a href="{{ site.links.google_scholar }}" class="icon-link" title="Google Scholar" aria-label="Google Scholar">{% include icon.html name="google-scholar" %}</a>{% endif %}
{% if site.links.github and site.links.github != "" %}<a href="{{ site.links.github }}" class="icon-link" title="GitHub" aria-label="GitHub">{% include icon.html name="github" %}</a>{% endif %}
{% if site.links.linkedin and site.links.linkedin != "" %}<a href="{{ site.links.linkedin }}" class="icon-link" title="LinkedIn" aria-label="LinkedIn">{% include icon.html name="linkedin" %}</a>{% endif %}
{% if site.links.orcid and site.links.orcid != "" %}<a href="{{ site.links.orcid }}" class="icon-link" title="ORCID" aria-label="ORCID">{% include icon.html name="orcid" %}</a>{% endif %}
</div>
<p style="margin-top: var(--space-4);">I am an electrical and electronic engineer from Sri Lanka. I work with Farbe Technologies and the Department of Electrical and Electronic Engineering at the University of Peradeniya, on projects that combine sensing hardware, signal processing and machine learning.</p>
{% if site.email %}<p style="margin-top: var(--space-2);"><strong>Email:</strong> <a href="mailto:{{ site.email }}">{{ site.email }}</a>{% if site.email_work %} · <a href="mailto:{{ site.email_work }}">{{ site.email_work }}</a> (work){% endif %}</p>{% endif %}
</div>
</div>
</div>

<div class="section-card">
<h3>Education</h3>
<ul>
{% for education in site.data.pi[0].education %}
<li>{{ education }}</li>
{% endfor %}
</ul>
</div>

<div class="section-card">
<h3>Research interests</h3>

- **Computer vision in the wild:** continuous, camera-based monitoring of crops in real outdoor conditions ([Watching Tea Grow]({{ '/projects/tea-growth/' | relative_url }}))
- **Neural representations and imaging:** activation functions for implicit neural representations ([NASA-INR]({{ '/projects/nasa-inr/' | relative_url }})) and efficient, selective high-resolution capture ([Foveated Vision]({{ '/projects/foveated-vision/' | relative_url }}))
- **Wearable sensing and signal processing:** IMU-based motion capture, gait analysis and rotation separation ([RSS]({{ '/projects/rss/' | relative_url }}))
- **Environmental systems modelling:** physical simulation of Sri Lanka’s tank cascades ([Following the Water]({{ '/projects/tank-cascade/' | relative_url }}))

</div>

{% if site.data.awards %}
<div class="section-card" markdown="0">
<h3>Awards and honours</h3>
<ul class="award-list">
{% for award in site.data.awards %}
<li class="award-item">
<span class="year-badge">{{ award.year }}</span>
<div>
<div class="award-name">{{ award.name }}</div>
{% if award.org %}<div class="award-org">{{ award.org }}</div>{% endif %}
{% if award.detail %}<div class="award-detail">{{ award.detail }}</div>{% endif %}
</div>
</li>
{% endfor %}
</ul>
</div>
{% endif %}

<div class="section-card">
<h3>Skills and tools</h3>

- **Programming and ML:** Python, PyTorch, NumPy, pandas, scikit-learn, OpenCV, Matplotlib
- **Computer vision:** image segmentation (U-Net, SegFormer, DeepLabV3, FPN, LinkNet), implicit neural representations, image-quality evaluation (PSNR, SSIM), dataset annotation with Label Studio
- **Sensing and hardware:** IP cameras with RTSP capture, environmental sensors, single-board computers and microcontrollers, wearable IMU systems
- **Modelling and analysis:** growth-curve modelling, PCA and clustering, blind source separation, biomechanical modelling with OpenSim, physical simulation with NetworkX
- **Tooling:** Git, FFmpeg, pytest, config-driven reproducible experiment pipelines

</div>
