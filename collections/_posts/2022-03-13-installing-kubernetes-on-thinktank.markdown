---
layout: post
title:  "installing kubernetes on thinktank"
date:   2022-03-13 01:14:50
categories: site
---
So a fun way to use sunday, right?

all my current sites are uploaded to my private docker account and run using docker compose.

Switching it up to be run via kubernetes, yay.

thinktank isn't allowed to have hand configuration, so I'm starting by setting up ansible to install kubernetes in the piece sitting on rinzler.

..  are you interested in buying a bridge?

I have shit to do.

installed, by hand:
minikube
kubectl
k9s
linkerd
linkerd-viz

{% highlight bash %}
linkerd viz dashboard --address 0.0.0.0
{% endhighlight %}

at this point, I could see linkerd in my browser window.

but only after I installed ModHeader and set my Host header to web.linkerd-viz.svc

{% highlight bash%}
{% endhighlight %}

{% graphviz neato %}
digraph {
grid [label=<
<table>
<tr><td>grid</td></tr>
<tr><td>dom0</td></tr>
</table>
>];
thinktank [label=<
<table>
<tr><td>thinktank</td></tr>
<tr><td>newprod</td></tr>
</table>
>];
clu [label=<
<table>
<tr><td>clu</td></tr>
<tr><td>oldprod</td></tr>
</table>
>];
rinzler [label=<
<table>
<tr><td>rinzler</td></tr>
<tr><td>olddev</td></tr>
</table>
>];
dockercontainers [label=<
<table>
<tr><td>containers</td></tr>
<tr><td>vueslasher</td></tr>
<tr><td>kite</td></tr>
<tr><td>bluemoon</td></tr>
<tr><td>lips</td></tr>
<tr><td>indigo</td></tr>
<tr><td>rockit</td></tr>
<tr><td>newvueproject</td></tr>
<tr><td>jindai</td></tr>
<tr><td>ver</td></tr>
</table>
>];
grid -> rinzler;
grid -> clu;
grid -> thinktank;
thinktank -> dockercontainers;
}
{% endgraphviz %}

following this [private docker images in kubernetes guide](https://www.linuxtechi.com/setup-private-docker-registry-kubernetes/) to get local docker image repo going

failed at pulling the image, so I nuked the whole cluster and re-installed linkerd and linkerd viz.

Currently attempting to setup [these instructions](https://phoenixnap.com/kb/set-up-a-private-docker-registry#ftoc-heading-4) for setting up a private docker repo.

Currently at 'generating keys', on thinktank:/opt/registry

using instructions from [these instructions](https://deliciousbrains.com/ssl-certificate-authority-for-local-https-development/) to setup a local CA for sectorfour

whee.  Lots of copy and paste commands and <strike>I'm my own grandpa</strike> I'm my own CA.

{% graphviz neato %}
digraph {
docker [shape=rect];

docker -> kubernetes;
docker -> container;
container -> nginx;
}
{% endgraphviz %}

but that's simple stuff what about certs
{% graphviz neato %}
digraph {
"SUPER SECRET SAFE";
client;
server;
"CA private key";
}
{% endgraphviz %}

{% highlight Makefile %}
all : sectorfourCA.pem registry.sectorfour.crt

clean :
        rm -f sectorfourCA.key
        rm -f sectorfourCA.pem
        rm -f registry.sectorfour.key
        rm -f registry.sectorfour.csr

sectorfourCA.key :
        openssl genrsa -des3 -out sectorfourCA.key 2048

sectorfourCA.pem : sectorfourCA.key
        openssl req -x509 -new -nodes -key sectorfourCA.key -sha256 -days 1825 -out sectorfourCA.pem

registry.sectorfour.key :
        echo "Creating site private key"
        openssl genrsa -out registry.sectorfour.key 2048

registry.sectorfour.csr : registry.sectorfour.key
        echo "creating Certificate Signing Request"
        openssl req -new -key registry.sectorfour.key -out registry.sectorfour.csr

registry.sectorfour.crt : sectorfourCA.pem sectorfourCA.key registry.sectorfour.csr registry.sectorfour.crt registry.sectorfour.ext
        openssl x509 -req -in registry.sectorfour.csr -CA sectorfourCA.pem -CAkey sectorfourCA.key -CAcreateserial -out registry.sectorfour.crt -days 825 -sha256 -extfile registry.sectorfour.ext
{% endhighlight %}

this also requires a file named registry.sectorfour.ext with contents

{% highlight ruby %}
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature, nonRepudiation, keyEncipherment, dataEncipherment
subjectAltName = @alt_names

[alt_names]
DNS.1 = registry.sectorfour
{% endhighlight %}

to configure kubernetes to access the server
{% highlight bash %}
kubectl create secret generic regcred --from-file=.dockerconfigjson=/home/meleneth/.docker/config.json --type=kubernetes.io/dockerconfigjson
{% endhighlight %}

BANGARANG

The reason kubernetes couldn't pull images is because I needed the CA installed into minikube.
after installing sectorfourCA.pem into ~/.minikube/certs I needed to use this command to start the cluster
{% highlight bash %}
minikube start --embed-certs
{% endhighlight %}

WE BE KRUNKIN

had another issue after this, but it turned out I had too much CPU assigned to my pods to be able to run.  Once I turned down the cpu % they all were able to start.

These commands were helpful in diagnosing this issue
{% highlight bash %}
kubectl describe pods web-7bd9d4f87d-mm5lz -n kafkaball
kubectl describe node
{% endhighlight %}

Now to figure out ingress routing w/linkerd in production, which is where I started.  AGES. ago.


