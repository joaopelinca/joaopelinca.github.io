---
layout: page
title: Projects & Skills
color: crimson
blurb: My work in Python, MATLAB, and other kinesiology tools
order: 2
---

This page collects the computational work I've done in kinesiology courses at the University of Calgary: data analysis in Python, signal processing in MATLAB, and the tools I used to build this site. Each project below links to a full write-up with figures and code.

{% assign sorted_posts = site.posts | sort: "order" %}
{% for post in sorted_posts %}
{% assign t = post.title | split: " — " %}
## [{{ t[0] }}]({{ post.url | relative_url }})

{% if t[1] %}**{{ t[1] }}**{% endif %}

{{ post.description }}

[Read the write-up]({{ post.url | relative_url }}){: .more aria-label="Read the write-up: {{ t[0] }}" }
{% unless forloop.last %}
---
{% endunless %}
{% endfor %}
