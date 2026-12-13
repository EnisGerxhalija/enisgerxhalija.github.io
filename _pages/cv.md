---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
hide_title: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* PhD, University of Cambridge, 2026-present
* MPhys in Physics, University of Oxford, 2020-2024

Research experience
======
* 2024-2025: Optical Radiometry, National Physical Laboratory, United Kingdom
  - Helped establish traceable calibration to SI primary standards for the European Space Agency [TRUTHS](https://www.esa.int/missions/about-us/directorates/earth-observation-programmes/truths) mission. For more information see more in my blog post (...).    
* 2025-2026: Climate Scientist, National Physical Laboratory, United Kingdom
  - 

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
