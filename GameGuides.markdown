---
layout: post
title:  Game Guides
date:   2017-11-13 20:57:11
categories: Guides
location: /GameGuides/
---

<ul>
{% for guide in site.game_guides %}
  <li><h2>
    <a href="{{ guide.url }}">{{ guide.title }}</a>
  </h2></li>
{% endfor %}
</ul>

