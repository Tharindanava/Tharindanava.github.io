---
title: "Publications"
layout: page
permalink: /publications/
---

# Publications

<input type="text" class="pub-search" id="pubSearch" placeholder="Filter by title, author, or year...">

<div class="section-card" id="pubList">
<h2>Conference Proceedings</h2>

{% bibliography --query @inproceedings %}

<h2>Preprints and Manuscripts</h2>

{% bibliography --query @unpublished %}
</div>

<p class="text-muted">Work under review is described on the <a href="{{ '/projects/' | relative_url }}">project pages</a>; full papers will be linked here after publication.</p>
