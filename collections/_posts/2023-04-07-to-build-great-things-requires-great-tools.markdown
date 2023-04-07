---
layout: post
title:  "to build great things requires great tools"
date:   2023-04-07 15:22:56
categories: site
---

First blocker: V does not have her own jekyll site.

Definition of Done:

Veronica has a jekyll site in git and her computer is configure to serve it in dev mode.

Commands exist that J can run that will deploy the built container to the site located at liz.applica.tion

ruby is not installed.  Installing ruby + devkit using ruy installer, 3.2.2-1

in elevated command prompt

ridk activate
gem install jekyll
pacman -Syy
pacman -Ss graphviz
pacman -S mingw-w64-x86_64-graphviz


in a user prompt

d:
cd \
jekyll new liz

jekyll serve


then install jekyll-graphviz as a plugin, and grab a copy of pooter to make new posts

