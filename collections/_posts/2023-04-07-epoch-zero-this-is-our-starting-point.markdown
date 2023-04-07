---
layout: post
title:  "Epoch Zero - This is our Starting Point"
date:   2023-04-07 13:19:45
categories: site
---

This is the state of the homelab as of today.  Calling this Epoch Zero because I don't have a previous diagram to start from, which means this is all we have.

We are at a complicated, not well monitored, not well maintained not well backed up state.

{% graphviz neato %}
digraph {
  fontname="Helvetica,Arial,sans-serif"
  node [fontname="Helvetica,Arial,sans-serif"]
  edge [fontname="Helvetica,Arial,sans-serif"]
  graph [fontsize=30 labelloc="t" label="" splines=true overlap=false rankdir = "LR"];
  ratio = auto;

  subgraph cluster_pi {
    style=filled;
    color=blue;
    label= "Raspberry Pi Cluster";
    pillbox1;
    pillbox2;
    pillbox3;
    pillbox4;
  }

  subgraph cluster_grid {
    style=filled;
    color=blue;
    label= "Grid VM Host";
    grid;
    clu;
    rinzler;
    tyreen;
    thinktank;
  }

  subgraph workstations {
    style=filled;
    color=blue;
    label="Workstations";
    quorra;
    bean;
  }


    quorra [ style = "filled, bold" penwidth = 5 fillcolor = "white" fontname = "Courier New" shape = "Mrecord" label =<<table border="0" cellborder="0" cellpadding="3" bgcolor="white"><tr><td bgcolor="black" align="center" colspan="2"><font color="white">quorra</font></td></tr><tr><td align="left">CPU:</td><td align="right">5900x</td></tr><tr><td align="left">RAM:</td><td align="right">128G</td></tr><tr><td align="left">Cores:</td><td align="right">12</td></tr><tr><td align="left">Purpose:</td><td>Workstation</td></tr></table>> ];
    bean [ style = "filled, bold" penwidth = 5 fillcolor = "white" fontname = "Courier New" shape = "Mrecord" label =<<table border="0" cellborder="0" cellpadding="3" bgcolor="white"><tr><td bgcolor="black" align="center" colspan="2"><font color="white">bean</font></td></tr><tr><td align="left">CPU:</td><td align="right">1950x</td></tr><tr><td align="left">RAM:</td><td align="right">128G</td></tr><tr><td align="left">Cores:</td><td align="right">16</td></tr><tr><td align="left">Purpose:</td><td>Workstation</td></tr></table>> ];

    pillbox1 [ style = "filled, bold" penwidth = 5 fillcolor = "white" fontname = "Courier New" shape = "Mrecord" label =<<table border="0" cellborder="0" cellpadding="3" bgcolor="white"><tr><td bgcolor="black" align="center" colspan="2"><font color="white">pillbox1</font></td></tr><tr><td align="left">CPU:</td><td align="right">ARM Cortex-A72</td></tr><tr><td align="left">RAM:</td><td align="right">8G</td></tr><tr><td align="left">Cores:</td><td align="right">4</td></tr><tr><td align="left">Purpose:</td><td align="right">Cluster Leader</td></tr></table>> ];
    pillbox2 [ style = "filled, bold" penwidth = 5 fillcolor = "white" fontname = "Courier New" shape = "Mrecord" label =<<table border="0" cellborder="0" cellpadding="3" bgcolor="white"><tr><td bgcolor="black" align="center" colspan="2"><font color="white">pillbox2</font></td></tr><tr><td align="left">CPU:</td><td align="right">ARM Cortex-A72</td></tr><tr><td align="left">RAM:</td><td align="right">8G</td></tr><tr><td align="left">Cores:</td><td align="right">4</td></tr><tr><td align="left">Purpose:</td><td align="right">Cluster Host</td></tr></table>> ];
    pillbox3 [ style = "filled, bold" penwidth = 5 fillcolor = "white" fontname = "Courier New" shape = "Mrecord" label =<<table border="0" cellborder="0" cellpadding="3" bgcolor="white"><tr><td bgcolor="black" align="center" colspan="2"><font color="white">pillbox3</font></td></tr><tr><td align="left">CPU:</td><td align="right">ARM Cortex-A72</td></tr><tr><td align="left">RAM:</td><td align="right">8G</td></tr><tr><td align="left">Cores:</td><td align="right">4</td></tr><tr><td align="left">Purpose:</td><td align="right">Cluster Host</td></tr></table>> ];
    pillbox4 [ style = "filled, bold" penwidth = 5 fillcolor = "white" fontname = "Courier New" shape = "Mrecord" label =<<table border="0" cellborder="0" cellpadding="3" bgcolor="white"><tr><td bgcolor="black" align="center" colspan="2"><font color="white">pillbox4</font></td></tr><tr><td align="left">CPU:</td><td align="right">ARM Cortex-A72</td></tr><tr><td align="left">RAM:</td><td align="right">8G</td></tr><tr><td align="left">Cores:</td><td align="right">4</td></tr><tr><td align="left">Purpose:</td><td align="right">Cluster Host</td></tr></table>> ];

    grid [ style = "filled, bold" penwidth = 5 fillcolor = "white" fontname = "Courier New" shape = "Mrecord" label =<<table border="0" cellborder="0" cellpadding="3" bgcolor="white"><tr><td bgcolor="black" align="center" colspan="2"><font color="white">grid</font></td></tr><tr><td align="left">CPU:</td><td align="right">5600X</td></tr><tr><td align="left">RAM:</td><td align="right">128G</td></tr><tr><td align="left">Cores:</td><td align="right">6</td></tr><tr><td align="left">Purpose:</td><td align="right">Cluster Host</td></tr></table>> ];
    rinzler [ style = "filled, bold" penwidth = 5 fillcolor = "white" fontname = "Courier New" shape = "Mrecord" label =<<table border="0" cellborder="0" cellpadding="3" bgcolor="white"><tr><td bgcolor="black" align="center" colspan="2"><font color="white">rinzler</font></td></tr><tr><td align="left">RAM:</td><td align="right">16G</td></tr><tr><td align="left">Cores:</td><td align="right">6</td></tr><tr><td align="left">OS</td><td align="right">bookworm</td></tr><tr><td align="left">Purpose:</td><td align="right">Dev Server</td></tr></table>> ];
    clu [ style = "filled, bold" penwidth = 5 fillcolor = "white" fontname = "Courier New" shape = "Mrecord" label =<<table border="0" cellborder="0" cellpadding="3" bgcolor="white"><tr><td bgcolor="black" align="center" colspan="2"><font color="white">clu</font></td></tr><tr><td align="left">RAM:</td><td align="right">16G</td></tr><tr><td align="left">Cores:</td><td align="right">6</td></tr><tr><td align="left">OS</td><td align="right">bookworm</td></tr><tr><td align="left">Purpose:</td><td align="right">Dev Server</td></tr></table>> ];
    thinktank [ style = "filled, bold" penwidth = 5 fillcolor = "white" fontname = "Courier New" shape = "Mrecord" label =<<table border="0" cellborder="0" cellpadding="3" bgcolor="white"><tr><td bgcolor="black" align="center" colspan="2"><font color="white">thinktank</font></td></tr><tr><td align="left">RAM:</td><td align="right">16G</td></tr><tr><td align="left">Cores:</td><td align="right">6</td></tr><tr><td align="left">OS</td><td align="right">bookworm</td></tr><tr><td align="left">Purpose:</td><td align="right">Dev Server</td></tr></table>> ];
    tyreen [ style = "filled, bold" penwidth = 5 fillcolor = "white" fontname = "Courier New" shape = "Mrecord" label =<<table border="0" cellborder="0" cellpadding="3" bgcolor="white"><tr><td bgcolor="black" align="center" colspan="2"><font color="white">tyreen</font></td></tr><tr><td align="left">RAM:</td><td align="right">16G</td></tr><tr><td align="left">Cores:</td><td align="right">6</td></tr><tr><td align="left">OS</td><td align="right">bookworm</td></tr><tr><td align="left">Purpose:</td><td align="right">DB Server</td></tr></table>> ];

clu -> "clu.sectorfour"[href="http://clu.sectorfour"];
pillbox1 -> "applica.tion" [href="http://applica.tion"];
}


{% endgraphviz %}


