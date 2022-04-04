---
layout: post
title:  Instrument Setup
date:   2021-11-26 02:50:11
categories: music
---

Heres my current wiring diagram for my setup

{% graphviz neato %}
digraph {
  node [shape=square, style=filled];
  AudioInterface [fillcolor=red];
  Mixer [fillcolor=red];
  PC [fillcolor=brown];
  TR8S [label="TR8S\lch9\r", fillcolor=blue];
  MC707 [label="MC707\lch1-8\r", fillcolor=blue];
  MinilogueXd [label="MinilogueXd\lch11\r", fillcolor=blue];
  Peak [label="Peak\lch10\r", fillcolor=blue];
  MOTU [label="MOTU\l", fillcolor=green];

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

Working out the config for the 61SLMKIII and the synths working together.

First step, figure out which MIDI channels we want.

1. I think 1-8 for the MC-707
1. 9 for TR8-S (16 for kit)
1. 10 for Peak
1. 11 for MinilogueXd

Devices are configured, keyboard is almost configured.

Next step in the setup is to integrate the patchbay.  This will allow easy 1-off integration of whatever box.  Need to work out the details of what my normal setup will be and what patch possibilities I'll be interested in.

Sidechain processing on TR8-S is a thing, so want to be able to input to that.  Also want to be able to input to the MC-707.  Should be able to route whatever through the hologram, and should be able to attach the typhon or whatever other synth (T3B needs some love)

FIXME  categorize music entries
