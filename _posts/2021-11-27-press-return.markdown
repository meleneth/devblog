---
layout: post
title:  "9:14 PM press return"
date:   2021-11-27 21:14:11
---
I don't know what this post is supposed to be about, but I need to write it to find the answer.

Now that blog compiling is a thing again via a docker image w/jekyll and graphviz installed, writing seems worthwhile.  Reading, now that's another matter..

I want to learn in Krita how to use the deformation tools to fix sketch mistakes.

Some websites are deployed on thinktank via docker containers.  This feels very good, and I'm looking forward to decommissioning rinzler and clu as that process completes.

{% graphviz neato %}
digraph {
  node [shape=square, style=filled];
  grid [fillcolor=purple];
  rinzler [fillcolor=purple];
  clu [fillcolor=purple];
  thinktank [fillcolor=purple];
  tyreen [fillcolor=purple];

  node [shape=oval, style=filled];
  rockit;
  bluemoon;
  vueslasher;
  newvueproject;

  grid -> clu [label="Xen VM", color=blue];
  grid -> rinzler [label="Xen VM", color=blue];
  grid -> thinktank [label="Xen VM", color=blue];
  grid -> tyreen [label="Xen VM", color=blue];

  thinktank -> rockit [label=Docker, color=yellow]
  thinktank -> bluemoon [label=Docker, color=yellow]
  thinktank -> vueslasher [label=Docker, color=yellow]
  thinktank -> datawires [label=Docker, color=yellow]
  thinktank -> newvueproject [label=Docker, color=yellow]
}

{% endgraphviz %}
