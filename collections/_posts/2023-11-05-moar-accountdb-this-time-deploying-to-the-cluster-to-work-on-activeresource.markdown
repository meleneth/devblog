---
layout: post
title:  "moar accountdb, this time deploying to the cluster to work on ActiveResource"
date:   2023-11-05 16:53:37
categories: site
---

so I just spent some time making account-service.chimera.applica.tion resolve internally.

I also disabled ipv6 resolution in my local nameserver, saving tons of log messages.

I should be able to make a docker container to deploy the rails project and get it into the terraform pretty easily.

I want that because I want a 'going to work next time I just try the command' setup to test out ActiveRecord.

so first I'm going to sabotage the script so it doesn't get run accidenltly and lose my work.




Find me in /home/meleneth/Documents/devblog/collections/_posts/2023-11-05-moar-accountdb-this-time-deploying-to-the-cluster-to-work-on-activeresource.markdown

[example link](http://example.org)

Jekyll also offers powerful support for code snippets:

{% highlight ruby %}
def print_hi(name)
  puts "Hi, moar accountdb, this time deploying to the cluster to work on ActiveResource"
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
