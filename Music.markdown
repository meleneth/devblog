---
layout: post
title:  Music
date:   2017-11-13 20:57:11
categories: music
location: /Music/
---

<h1>Music</h1>
<ul>
{% for music in site.musics %}
  <li><h2>
    <a href="{{ music.url }}">{{ music.title }}</a>
  </h2></li>
{% endfor %}
</ul>

