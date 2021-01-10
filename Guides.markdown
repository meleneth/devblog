---
layout: post
title:  Guides
date:   2017-11-13 20:57:11
categories: Guides
location: /Guides/
---

<h1>Patterns</h1>
<ul>
{% for guide in site.infrastructure_guides %}
  <li><h2>
    <a href="{{ guide.url }}">{{ guide.title }}</a>
  </h2></li>
{% endfor %}
</ul>

