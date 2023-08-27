---
layout: post
title:  "RBS for FirstStanza"
date:   2023-06-21 23:01:07
categories: site
---

I'm hoping RBS can be used so I can't do things like pass a Strength when I have a Dexterity, even though both are represented as integers.



Find me in /home/meleneth/Documents/devblog/collections/_posts/2023-06-21-rbs-for-firststanza.markdown

Jekyll also offers powerful support for code snippets:

{% highlight ruby %}
def print_hi(name)
  puts "Hi, RBS for FirstStanza"
end
print_hi('Tom')
#=> prints 'Hi, Tom' to STDOUT.
{% endhighlight %}

and graphviz visualizations:

{% graphviz neato %}
digraph {
node [shape=circle, style=filled];
Kafka      -> "Service Mesh"
GraphQL    -> "Service Mesh"
WebServer1 -> "Service Mesh"
WebServer2 -> "Service Mesh"
WebServer3 -> "Service Mesh"
}
{% endgraphviz %}
