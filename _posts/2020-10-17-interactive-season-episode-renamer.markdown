---
layout: post
title:  "interactive season episode renamer"
date:   2020-10-17 22:13:30
categories: site
---

{% graphviz neato %}
digraph {
node [shape=circle, style=filled];
idle -> "main_menu"
"main_menu" -> "season_select"
"season_select" -> "file_select"
"file_select" -> "unmatched_episode_select"
}
{% endgraphviz %}


{% highlight python %}
def foo(bar):
  pass
{% endhighlight %}
