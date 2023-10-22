---
layout: post
title:  "cluster shenanigains"
date:   2023-09-03 15:21:52
categories: site
---
Not having remote cluster access to the pi cluster just broke all over me, like the kitchen sink right now.

Sigh.

Working on getting external config working so I can terraform the setup.

namespaces: 

{% highlight bash %}
abe
application-home
arena
avatars
bluemoon
calendar
datawires
devblog
jindai
kite
kube-system
liz
login
newrelic
orion
pillbox1
timeline
{% endhighlight %}


sudo kubectl config view --raw

was very useful to get the auth details, easy to move to another machine.  thinktank can access cluster k9s now.

Terraform is working from thinktank against the cluster as well.

Currently working w/just the devblog namespace trying to get something data driven and reusable going.

modules seems to be the right way to do this, but I don't have the syntax nailed yet.  The name in particular seems 'off'.

ugh.  Templator no longer works at all.  Re-implementing it in vue + vite turned out to be a thing.

I don't have the CSS lined up yet, but tailwind is in the mix.

However I just reached functional, so I'm going to use the tool to import things from terraform en masse

first: define the blank provider entries to import into

{% highlight kubernetes %}
resource "kubernetes_namespace" "%s" {
}

resource "kubernetes_deployment" "%s" {
  metadata {
    namespace = "%s"
    name = "web"
  }
}
{% endhighlight %}

next: import them

terraform import kubernetes_namespace.%s %s
terraform import kubernetes_deployment.%s %s/web

and create moved entries:

{% highlight kubernetes %}
module "%s_namespace" {
  source = "./modules/mel_namespace"
  namespace = "%s"
}

module "%s_deployment" {
  source    = "./modules/mel_deployment"
  name      = "%s"
  namespace = "%s"
}

moved {
  from = kubernetes_namespace.%s
  to = module.mel_namespace.kubernetes_namespace.mel_namespace
}

moved {
  from = kubernetes_deployment.%s
  to = module.%s_deployment.kubernetes_deployment.deployment
}
{% endhighlight %}

terraform plan ahoyhoy!

so worked that all out, including making a somewhat difficult thing to be able to specify env vars to the module

{% highlight kubernetes %}
dynamic "env" {
  for_each = var.env_vars
  content {
    name     = env.key
    value    = env.value
  }
}
{% endhighlight %}


now trying to get full import working on one setup to be able to make a larger module

{% highlight kubernetes %}
terraform import kubernetes_service.devblog devblog/web-svc
{% endhighlight %}

big import 

{% highlight shell %}
terraform import module.%s_deployment.kubernetes_namespace.namespace %s
terraform import module.%s_deployment.kubernetes_ingress_v1.ingress %s/%s
terraform import module.%s_deployment.kubernetes_deployment.deployment %s/web-svc
terraform import module.%s_deployment.kubernetes_service.service %s/web-svc
terraform import module.%s_deployment.kubernetes_service_account.service_account %s/web
{% endhighlight %}

so it turns out terraform import is really good, even when modular-ised.

at this rate, I'm actually going to have to figure out why UUID columns don't work in ruby-graphql

I'm ok taking the win I got so far w/terraform and just dealing with having to set the creds by hand - I was having to do that anyways.

Do we need a private kanban next?  Is it neccessary to write such a thing?

Is it time to start shipping datawires apps yet?

DataView broke out, hack the planet?

it feels like tyreen should have some interesting postgres databases ready to go.
