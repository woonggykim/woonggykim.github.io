---
title: "Curriculum Vitae"
permalink: /cv/
description: "Experience, education, papers and patents of Woonggy Kim, embedded software engineer."
---
<p class="actions"><a class="btn" href="/assets/Woonggy_Kim_CV.pdf">Download CV (PDF)</a> <a href="mailto:woonggy@woonggy.kim">woonggy@woonggy.kim</a></p>

## Experience

{% include experience.html full=true %}

## Education

{% for e in site.data.education %}
<section class="job"><p class="when">{{ e.year }}</p><div><h3>{{ e.degree }}</h3><p class="meta"><b>{{ e.school }}</b></p>{% if e.note %}<p>{{ e.note }}</p>{% endif %}</div></section>
{% endfor %}

## Papers

{% include publications.html %}

## Patents

{% include patents.html %}
