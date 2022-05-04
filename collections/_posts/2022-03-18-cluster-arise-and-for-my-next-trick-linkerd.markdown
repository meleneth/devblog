---
layout: post
title:  "cluster arise and for my next trick linkerd"
date:   2022-03-18 00:07:25
categories: site
---
install nginx as a ingress

Sigh.

So - it's working on my Docker for Desktop k8s but not on my linux minikube.

stripped ingress from everywhere (had it as plugin, manually installed, and shimmed into the deployment).

{% highlight bash %}
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.0.0/deploy/static/provider/cloud/deploy.yaml
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.0.0/deploy/static/provider/baremetal/deploy.yaml
kubectl get pods --all-namespaces -l app.kubernetes.io/name=ingress-nginx
{% endhighlight %}

had a bit of success (got to a nginx 404 at least) with the above setup

{% highlight bash %}
kubectl port-forward service/ingress-nginx-controller 8080:80 -n ingress-nginx --address=172.16.0.20
kubectl create ingress kafkaball --class=nginx --rule=kafkaball.sectorfour/*=web-svc:80 -n kafkaball
kubectl create ingress newvueproject --class=nginx --rule=newvueproject.sectorfour/*=web-svc:80 -n newvueproject
{% endhighlight %}

apparently the error was because  was forcing a Host header.  Sigh.

So now the problem is that I can only see it w/the proxy, and the proxy only works while I'm running a command and falls over under testing conditions.

well, that's a problem all right.  It's just not a problem I'm fixing right now.

So for now I have nginx setup as a reverse proxy with enough magic to let the hand-run proxy patch the gap between 80 and 8080

<pre>
server {
  listen 172.16.0.20:80 default_server;
  location / {
    proxy_pass http://172.16.0.20:8080;
    proxy_set_header Host $host;
  }
}
</pre>

which works decent and lets me move on and do some other things until I get it working for real.


{% highlight ruby %}
def print_hi(name)
  puts "Hi, cluster arise and for my next trick linkerd"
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
