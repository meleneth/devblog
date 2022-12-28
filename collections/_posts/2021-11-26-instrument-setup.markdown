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
  subgraph row_1 {
    MinilogueXd [label="MinilogueXd\lch11\r", fillcolor=blue];
    Peak [label="Peak\lch10\r", fillcolor=blue];
    MC707 [label="MC707\lch1-8\r", fillcolor=blue];
  };
  subgraph row_2 {
    MOTU [label="MOTU\l", fillcolor=green];
    Minibrute2S [label="Minibrute2S\lch13\r", fillcolor=blue];
    SL61MKIII [label="SL61MKIII", fillcolor=brown];
  };
  PC [fillcolor=brown];
  TR8S [label="TR8S\lch9\r", fillcolor=blue];
  CloudLifter [label="CloudLifter", fillcolor=blue];
  SM7B [label="SM7B", fillcolor=blue];

  PC -> AudioInterface [label=USB, color=blue];
  PC -> MOTU [label=USB, color=blue];
  PC -> TR8S [label=USB, color=blue];
  PC -> MC707 [label=USB, color=blue];
  PC -> MinilogueXd [label=USB, color=blue];
  PC -> Peak [label=USB, color=blue];

  SM7B -> CloudLifter [label=XLR, color=black];
  CloudLifter -> AudioInterface [label=XLR, color=black];

  MC707 -> AudioInterface [label=TS, color=red];
  Minibrute2S -> AudioInterface [label=TS, color=red];
  MinilogueXd -> AudioInterface [label=TS, color=red];
  Peak -> AudioInterface [label=TS, color=red];
  TR8S -> AudioInterface [label=TS, color=red];
  MOTU -> MinilogueXd [label=MIDI, color=black];
  MOTU -> MC707 [label=MIDI, color=black];
  MOTU -> TR8S [label=MIDI, color=black];
  MOTU -> Peak [label=MIDI, color=black];
  MOTU -> Minibrute2S [label=MIDI, color=black];
  SL61MKIII -> MOTU [label=MIDI, color=black];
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
