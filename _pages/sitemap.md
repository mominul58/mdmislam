---
layout: archive
title: "Sitemap"
permalink: /sitemap/
author_profile: true
---

{% include base_path %}

## Pages

* [Home]({{ base_path }}/)
{% for link in site.data.navigation.main %}* [{{ link.title }}]({{ base_path }}{{ link.url }})
{% endfor %}
{% assign sections = "publications,talks" | split: "," %}
{% for s in sections %}
## {% if s == "talks" %}Conferences{% else %}Publications{% endif %}

{% assign docs = site[s] | sort: "order" %}{% for d in docs %}* [{{ d.title }}]({{ base_path }}{{ d.url }})
{% endfor %}
{% endfor %}
## Updates

{% for post in site.posts %}* [{{ post.title }}]({{ base_path }}{{ post.url }})
{% endfor %}
