---
permalink: /
title: "Geospatial science for water and climate risk"
description: "Md. Mominul Islam works on GIS, hydrology and explainable AI for flood susceptibility, hydroclimatic extremes and multi-hazard risk."
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

{% include base_path %}

I hold an MS in Geography and Environment from Shahjalal University of Science and Technology (completed November 2026) and work as a GIS Analyst (Water Resources) at SPEKTER GmbH. I combine Earth observation, hydrological and hydraulic modelling, and explainable machine learning to investigate flood susceptibility, hydroclimatic extremes and multi-hazard risk.

My work includes [10 published peer-reviewed articles]({{ base_path }}/publications/), [19 manuscripts under review]({{ base_path }}/research/#manuscripts-under-review) and [FloodML-Geo]({{ base_path }}/software/#floodml-geo), an open-source QGIS plugin for machine-learning flood susceptibility mapping.

**I am seeking a PhD focused on compound climate risk, flood modelling and watershed digital twins.** [Get in touch by email](mailto:{{ site.author.email }}).

## Goals

* To develop innovative, data-driven approaches that connect geospatial science, hydrology, AI, and climate research to better understand environmental risks.
* To translate research into practical solutions for resilient communities, sustainable water systems, and climate-informed decision-making.

## Selected work

* [What Shapes Earthquake Risk in Bangladesh?](https://doi.org/10.1007/s41748-026-01089-4) Physical and social factors assessed through spatial meta-regression. *Earth Systems and Environment*, 2026.
* [Urban vegetation, surface heat and cooling priorities in Sylhet](https://doi.org/10.1016/j.scs.2026.108199). *Sustainable Cities and Society* 154, 108199.
* [MS thesis on compound hydroclimatic risk]({{ base_path }}/research/#theses) in Bangladesh's Teesta River Basin.

## Latest updates

{% for post in site.posts limit:3 %}
* {{ post.date | date: "%-d %B %Y" }}: [{{ post.title }}]({{ base_path }}{{ post.url }})
{% endfor %}
