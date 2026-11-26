---
layout: page
title: Projects & Skills
icon: fas fa-diagram-project
order: 2
---

This page collects the computational work I've done in kinesiology courses at the University of Calgary: data analysis in Python, signal processing in MATLAB, and the tools I used to build this site. Each project below links to a full write-up with figures and code.

{% assign sorted_posts = site.posts | sort: "order" %}
{% for post in sorted_posts %}
## [{{ post.title }}]({{ post.url | relative_url }})
{{ post.description }}
{% unless forloop.last %}
---
{% endunless %}
{% endfor %}
