---
layout: post
title:  "Instrument Setup II"
date:   2022-09-27 22:08:30
categories: music
---
Heres my current wiring diagram for my setup

It's a little nutty, it uses 2 MelPC's and 2 audio interfaces.

This is so that OBS (which only supports 2 channels) can get a post-Ableton mix as a live stream

{% graphviz neato %}
digraph {
  node [shape=square, style=filled];
  "AudioInterface 6i6" [fillcolor=red];
  "AudioInterface 18i8" [fillcolor=red];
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

  VeePC [fillcolor=brown];
  MelPC [fillcolor=brown];
  TR8S [label="TR8S\lch9\r", fillcolor=blue];
  CloudLifter [label="CloudLifter", fillcolor=blue];
  SM7B [label="SM7B", fillcolor=blue];

  "AudioInterface 18i8" -> "AudioInterface 6i6" [label="Left Channel", color=red]
  "AudioInterface 18i8" -> "AudioInterface 6i6" [label="Right Channel", color=red]

  VeePC -> "AudioInterface 6i6" [label=USB, color=blue];

  MelPC -> "AudioInterface 18i8" [label=USB, color=blue];
  MelPC -> MOTU [label=USB, color=blue];
  MelPC -> TR8S [label=USB, color=blue];
  MelPC -> MC707 [label=USB, color=blue];
  MelPC -> MinilogueXd [label=USB, color=blue];
  MelPC -> Peak [label=USB, color=blue];

  SM7B -> CloudLifter [label=XLR, color=black];
  CloudLifter -> "AudioInterface 18i8" [label=XLR, color=black];

  MC707 -> "AudioInterface 18i8" [label=TS, color=red];
  Minibrute2S -> "AudioInterface 18i8" [label=TS, color=red];
  MinilogueXd -> "AudioInterface 18i8" [label=TS, color=red];
  Peak -> "AudioInterface 18i8" [label=TS, color=red];
  TR8S -> "AudioInterface 18i8" [label=TS, color=red];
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
