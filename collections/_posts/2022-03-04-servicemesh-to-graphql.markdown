---
layout: post
title:  "servicemesh to graphql"
date:   2022-03-04 21:43:22
categories: site
---

starting with: 
{% highlight bash %}
docker run -p 80:80 -it meleneth/kafkaball-api
{% endhighlight %}

install linkerd (from https://linkerd.io/2.10/getting-started/ )
{% highlight bash %}
curl --proto '=https' --tlsv1.2 -sSfL https://run.linkerd.io/install | sh
linkerd check --pre
linkerd install | kubectl apply -f -
linkerd viz install | kubectl apply -f -
linkerd check
linkerd viz dashboard &
{% endhighlight %}

working and letting us get a web browser at http://localhost:80 

https://devopswithkubernetes.com/part-5/3-service-mesh

So servicemesh is fascinating and I need to understand proper graphql tieing so let's get this done.

so we have a docker image meleneth/kafkaball-api, step one: get it deployed in a kubernetes pod

This works if the image you are creating is a public image.

If you are on a private image, the documentation is https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/

I assume I'll be working out how to access my official Docker account and documenting it here.

Updated this file several times as I figured out wtf.

kafkaball.yml
{% highlight yaml %}
apiVersion: v1
kind: Namespace
metadata:
  name: kafkaball
  annotations:
    linkerd.io/inject: enabled
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: web
  namespace: kafkaball
---
apiVersion: v1
kind: Service
metadata:
  name: web-svc
  namespace: kafkaball
spec:
  ports:
  - name: http
    port: 80
    targetPort: 80
  selector:
    app: web-svc
  type: ClusterIP
---
apiVersion: apps/v1
kind: Deployment
metadata:
  annotations:
    linkerd.io/inject: enabled
  labels:
    app.kubernetes.io/name: web
    app.kubernetes.io/part-of: kafkaball
    app.kubernetes.io/version: v11
  name: web
  namespace: kafkaball
spec:
  replicas: 24
  selector:
    matchLabels:
      app: web-svc
      version: v11
  template:
    metadata:
      labels:
        app: web-svc
        version: v11
    spec:
      containers:
      - env:
        - name: WEB_PORT
          value: "80"
        image: meleneth/kafkaball-api
        name: web-svc
        ports:
        - containerPort: 80
          name: http
        resources:
          requests:
            cpu: 800m
      serviceAccountName: web
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: kafkaball-web-ingress
  namespace: kafkaball
spec:
  ingressClassName: nginx
  defaultBackend:
    service:
      name: web-svc
      port:
        number: 80
{% endhighlight %}

and to start it running:
{% highlight bash %}
kubectl apply -f kafkaball.yml
{% endhighlight %}

At this point

{% highlight bash %}
kubectl -n kafkaball port-forward svc/web-svc 80:80 --address=0.0.0.0
{% endhighlight %}

will let you access the web site - but this goes direct to the web-svc, and is not service meshed or load balanced.

Now we want to wrap the api access in linkerd to get the service mesh goodness

{% highlight bash %}
kubectl get -n kafkaball deploy -o yaml | linkerd inject - | kubectl apply -f -
{% endhighlight %}


Hours later..

It claims it's service meshed, but I'm not getting any live graphs in viz so who knows.

{% highlight bash %}
kubectl -n kafkaball port-forward svc/web-svc 8080:80 --address='0.0.0.0'
{% endhighlight %}

More hours later..

BANKAI

I had to modify the configuration to give each container more than 1/10 of a cpu, because load testing is now a thing meaning - the whole shebang works.

the port forward is on ingress-nginx/ingress-nginx-controller-54d8b558d4-56zmc

but I set the port forward with k9s, so I'm still not good on the bare metal

my yaml does not currently install the nginx ingress either - need one for 'system', and one for 'project'

and it shows up correctly in the dashboard when I benchmark the site.

I'm not going to claim it outperforms a single docker container running native yet, but it'll come.

