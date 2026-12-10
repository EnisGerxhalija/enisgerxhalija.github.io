---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* PhD, University of Cambridge (in progress)
<!-- Add earlier degrees here, e.g.
* MSci in Physics, University of X, 2023
-->

Research experience
======
<!-- e.g.
* 2023–present: PhD researcher, University of Cambridge
  * Topic: ...
  * Supervisor: ...
-->

Skills
======
<!-- e.g.
* Python (NumPy, Astropy, ...)
* Spectroscopy / photometry / radial velocities
-->

{% if site.publications.size > 0 %}
Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
{% endif %}

{% if site.talks.size > 0 %}
Talks
======
  <ul>{% for post in site.talks reversed %}
    {% include archive-single-talk-cv.html  %}
  {% endfor %}</ul>
{% endif %}

{% if site.teaching.size > 0 %}
Teaching
======
  <ul>{% for post in site.teaching reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
{% endif %}
