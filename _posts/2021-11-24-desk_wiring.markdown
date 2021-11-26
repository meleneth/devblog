---
layout: post
title:  Desk Wiring
date:   2020-12-08 20:57:11
categories: music git
---
{% graphviz neato %}
digraph {
  node [shape=square, style=filled];
  AudioInterface [fillcolor=red];
  PC [fillcolor=brown];
  TR8S [fillcolor=blue];
  MC707 [fillcolor=blue];
  PC -> AudioInterface [label=USB];
  PC -> TR8S [label=USB];
  MC707 -> AudioInterface [label=TS, color=red];
  TR8S -> AudioInterface [label=TS, color=red];
}
{% endgraphviz %}

{% graphviz neato %}
digraph {
  node [shape=circle, style=filled];
  S [fillcolor=black];
  A [fillcolor=yellow];
  B [fillcolor=red];
  C [fillcolor=blue];
  D [shape=doublecircle, fillcolor=green];
  S -> A [label=a];
  S -> B [label=b];
  A -> D [label=c];
  B -> D [label=d];
}
{% endgraphviz %}


