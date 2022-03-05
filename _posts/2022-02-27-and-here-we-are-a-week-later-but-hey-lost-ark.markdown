---
layout: post
title:  "and here we are a week later but hey lost ark"
date:   2022-02-27 00:08:30
categories: site
---
Find me in /home/meleneth/Documents/devblog/_posts/2022-02-27-and-here-we-are-a-week-later-but-hey-lost-ark.markdown

the thing for tonight is going to be

* k8s
* terraform
* service mesh - linkerd

have: kubernetes running inside my docker for windows desktop install

this is a nightmare project, nothing like waiting till 6pm sunday to do it.

I have enough other things I *must* be doing right now that this actually bubbled up.

So let's see.  

First, what service mesh to use - IIRC I wanted to use the one that in v2 was implemented w/go and rust.

OK, so I did some stuff. 

First, I installed k9s and linkerd (manual steps here, I'm on a windows box, moving on)

following instructions from https://linkerd.io/2.10/getting-started/

After that, I got linkerd running in the cluster

{% highlight bash %}
linkerd install --set proxyInit.runAsRoot=true | kubectl apply -f -
{% endhighlight %}

that was pretty happy.  Don't know how to use it, but it's running.

Next was installing emojivoto, just to prove that anything in my k8s setup was working correctly.
{% highlight bash %}
curl --proto '=https' --tlsv1.2 -sSfL https://run.linkerd.io/emojivoto.yml | kubectl apply -f -
{% endhighlight %}

which is fun, but doesn't get really fun until you can access it (and from outside, too!)
{% highlight bash %}
kubectl -n emojivoto port-forward svc/web-svc 9080:80 --address=0.0.0.0
{% endhighlight %}

but the port forward only lasts as long as the command is running.  So not perfect.

the end goal is it's "just running" and "fully accessable".  So we continue on.

this is a very interesting command to dissect.  It exports emojivoto's config, wraps it with service mesh paraphanelia, and gets it running again.
{% highlight bash %}
kubectl get -n emojivoto deploy -o yaml | linkerd inject - | kubectl apply -f -
{% endhighlight %}

after that, http://localhost:50750/namespaces/emojivoto became fascinating

kubernetes web dashboard
{% highlight bash %}
kubectl apply -f https://raw.githubusercontent.com/kubernetes/dashboard/v2.5.0/aio/deploy/recommended.yaml
{% endhighlight %}

and then visiting

http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/#/login


https://k8syaml.com/

wow, wish I would have found this earlier.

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

