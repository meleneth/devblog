---
layout: post
title:  "kubernetes finally doing the thing"
date:   2022-04-03 20:29:49
categories: site
---
So there's some craziness in my setup

'External listener' is a nginx proxy.
'kubernetes ingress' is a nginx proxy.
'container server' is a nginx server.

Here's thinktank.
{% graphviz neato %}
digraph {
node [shape=circle, style=filled];
thinktank [shape=rectangle]
ingress [label="nginx"]
container [label="nginx"]
extproxy [label="nginx"]

extproxy -> thinktank
thinktank -> ingress
ingress -> container
}
{% endgraphviz %}

build.sh for updating a deployment
{% highlight bash %}
#!/bin/bash
set -euxo pipefail

docker build . -t meleneth/vuehelper
docker tag meleneth/vuehelper registry.sectorfour:443/meleneth/vuehelper:latest
docker push registry.sectorfour:443/meleneth/vuehelper:latest
kubectl rollout restart deployment/web -n vuehelper
{% endhighlight %}
