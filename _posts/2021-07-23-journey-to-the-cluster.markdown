---
layout: post
title:  "journey to the cluster"
date:   2021-07-23 18:40:08
categories: site
---

Starting on the transition from 'docker images' to 'kubernetes cluster'.

Installed k9s

{% highlight cmd %}
choco install k9s
{% endhighlight %}

replaced the exe with a fresh copy, which probably wasn't really neccesary
find config file location

{% highlight cmd %}
k9s info
{% endhighlight %}

nothing seemed to matter in here, real thing was minikube was out to lunch

{% highlight cmd %}
minikube status
{% endhighlight %}

kube was broken

{% highlight cmd %}
minikube status
minikube update-context
minikube start
{% endhighlight %}

minikube appears to be running now, and is selectable in k9s

{% highlight cmd %}
λ minikube status
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
{% endhighlight %}

setting docker credentials so that kubernetes can use them to download docker images

uses access token setup in the docker account

{% highlight cmd %}
kubectl create secret docker-registry regcred --docker-server=https://index.docker.io/v2/ --docker-username=docker-username --docker-password=docker-access-token-created-from-website --docker-email=theemail@example.org
{% endhighlight %}

now, we need to configure the service account to use regcred by default

from

https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/#add-imagepullsecrets-to-a-service-account

{% highlight cmd %}
kubectl edit serviceaccounts
{% endhighlight %}

delete the resourceVersion: line

add these 2 lines at the bottom:

{% highlight cmd %}
imagePullSecrets:
- name: regcred
{% endhighlight %}

Should be able to start a single pod with a single docker container now

{% highlight cmd %}
kubectl run vueslasher --image=meleneth/vueslasher --restart=Always
{% endhighlight %}
