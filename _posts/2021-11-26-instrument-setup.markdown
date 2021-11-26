---
layout: post
title:  Instrument Setup
date:   2021-11-26 02:50:11
categories: music
---
{% graphviz neato %}
digraph {
  node [shape=square, style=filled];
  AudioInterface [fillcolor=red];
  Mixer [fillcolor=red];
  PC [fillcolor=brown];
  TR8S [fillcolor=blue];
  MC707 [fillcolor=blue];
  MinilogueXd [fillcolor=blue];
  Peak [fillcolor=blue];
  MOTU [fillcolor=green];

  PC -> AudioInterface [label=USB, color=blue];
  PC -> TR8S [label=USB, color=blue];
  PC -> MC707 [label=USB, color=blue];
  PC -> MinilogueXd [label=USB, color=blue];
  PC -> Peak [label=USB, color=blue];

  MinilogueXd -> Mixer [label=TS, color=red];
  Peak -> Mixer [label=TS, color=red];
  MC707 -> Mixer [label=TS, color=red];
  TR8S -> Mixer [label=TS, color=red];

  SLMKIII -> MOTU [label=MIDI, color=yellow];
  MOTU -> MinilogueXd [label=MIDI, color=yellow];
  MOTU -> MC707 [label=MIDI, color=yellow];
  MOTU -> TR8S [label=MIDI, color=yellow];
  MOTU -> Peak [label=MIDI, color=yellow];
}
{% endgraphviz %}
