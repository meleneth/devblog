---
layout: post
title:  "Terraform from scratch for managing existing kubernetes deployments"
date:   2023-10-29 15:49:18
categories: site
---
We'll start in a blank directory.

We need to tell Terraform we're working with kubernetes and how to talk to it.

{% highlight bash %}
cat > main.tf
provider "kubernetes" {
  config_path    = "~/.kube/config"
  config_context = "default"
}

terraform init
git init
git add main.tf
git commit -m "Starting spot"

cat > templates.tf
resource "kubernetes_namespace" "namespace" {}
resource "kubernetes_deployment" "deployment" {}
resource "kubernetes_ingress_v1" "ingress" {}
resource "kubernetes_service" "service" {}
resource "kubernetes_service_account" "service_account" {}


terraform import kubernetes_namespace.namespace devblog
terraform import kubernetes_deployment.deployment devblog/web-svc
terraform import kubernetes_ingress_v1.ingress devblog/devblog
terraform import kubernetes_service.service devblog/web-svc
terraform import kubernetes_service_account.service_account devblog/web
{% endhighlight %}

Now that the information has been cached from the cluster to the tfstate, we can use the tfstate to generate the deployment.tf file

{% highlight bash %}
terraform show > deployment.tf
rm templates.tf
git add deployment.tf
git commit -m "As imported deployment.tf"
{% endhighlight %}

Starting from the bottom and working our way up, we're just going to delete anything that Terraform is complaining about.

{% highlight bash %}
git add deployment.tf 
git commit -m "Minimally sliced config"
{% endhighlight %}

There are a couple of changes that terraform plan will apply here, but I'm ok with it.

{% highlight bash %}
terraform apply 
yes
{% endhighlight %}

Now that apply has gone through and our config and state are tracking each other, we need to simplify our config.  A lot of the values are built into the provider and we don't need to specify them for them to exist.

No better way than to work you way through line by line, deleting likely candidates.  If you run terraform apply and see changes, you removed too much and should back up.

This is only 1 out the the 14 sites we're running right now.  Let's use this terraform configuration to figure out what the differences are in the others.

First, we need to turn our resources into a module so we can re-use them.

modules is a magical directory name in Terraform.  We need a README.md as well

{% highlight bash %}
mkdir -p modules/mel_deployment
touch modules/mel_deployment/README.md
mv namespace.tf deployment.tf ingress.tf service.tf service_account.tf modules/mel_deployment

cat > deployment.tf
module "devblog_deployment" {
  source    = "./modules/mel_deployment"
  name      = "devblog"
  namespace = "devblog"
}
{% endhighlight %}

But there is a problem.  We haven't changed anything, just moved it around, yet Terraform wants to destroy and re-create everything.

{% highlight bash %}
cat > move.tf
moved {
  from = kubernetes_namespace.namespace
  to   = module.devblog_deployment.kubernetes_namespace.namespace
}

moved {
  from = kubernetes_deployment.deployment
  to   = module.devblog_deployment.kubernetes_deployment.deployment
}

moved {
  from = kubernetes_service.service
  to   = module.devblog_deployment.kubernetes_service.service
}

moved {
  from = kubernetes_service_account.service_account
  to   = module.devblog_deployment.kubernetes_service_account.service_account
}

moved {
  from = kubernetes_ingress_v1.ingress_v1
  to   = module.devblog_deployment.kubernetes_ingress_v1.ingress_v1
}
{% endhighlight %}

Find me in /home/meleneth/Documents/devblog/collections/_posts/2023-10-29-terraform-from-scratch-for-managing-existing-kubernetes-deployments.markdown

[example link](http://example.org)

Jekyll also offers powerful support for code snippets:

{% highlight ruby %}
def print_hi(name)
  puts "Hi, Terraform from scratch for managing existing kubernetes deployments"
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
