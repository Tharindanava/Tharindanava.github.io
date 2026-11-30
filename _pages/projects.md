---
title: "Projects"
layout: page
permalink: /projects/
---

{% include project-tabs.html current="all" %}

# Projects

Research and engineering projects I have worked on, from cameras watching tea grow under solar panels to motion sensors, neural representations and water simulators. Choose a project for the full story, with figures, videos and results.

<div class="project-grid" markdown="0">
{% for p in site.data.projects %}{% include project-card.html p=p %}{% endfor %}
</div>
