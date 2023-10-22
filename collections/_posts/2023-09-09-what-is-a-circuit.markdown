---
layout: post
title:  "what is a circuit"
date:   2023-09-09 22:02:14
categories: site
---
This is a very basic circuit.  It lights a LED from a battery, while protecting the LED from getting too much power and being burnt out.

Anode is the long leg, and is positive.
Cathode is the short leg, and is negative.

{% graphviz neato %}
digraph {
node [shape=circle, style=filled];
"battery (negative)" -> "led (cathode)"
"led (anode)" -> "470 ohm resistor"
"470 ohm resistor" -> "battery (positive)"
}
{% endgraphviz %}

Oddly enough, this circuit works the same exact way with the resistor coming after the LED - the amount of current flowing through the circuit as a whole doesn't change just because the resistor is in a different position.

{% graphviz neato %}
digraph {
node [shape=circle, style=filled];
"battery (negative)" -> "470 ohm resistor"
"470 ohm resistor" -> "led (cathode)"
"led (anode)" -> "battery (negative)"
}
{% endgraphviz %}

[basic LED circuit](https://www.youtube.com/watch?app=desktop&v=yQ2-yVXFMeE)

