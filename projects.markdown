---
layout: page
title: projects
permalink: /projects/
---

{% assign projects = site.projects | sort: "order" %}
{% for project in projects %}
## [{{ project.title }}]({{ project.url | relative_url }})

{{ project.summary }}
{% else %}
Coming soon.
{% endfor %}
