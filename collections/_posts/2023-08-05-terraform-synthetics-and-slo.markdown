---
layout: post
title:  "terraform synthetics and slo"
date:   2023-08-05 20:56:57
categories: site
---
[Terraform New Relic](https://registry.terraform.io/providers/newrelic/newrelic/latest/docs)

{% highlight bash %}
git clone https://github.com/tfutils/tfenv.git ~/.tfenv
{% endhighlight %}
add ~/.tfenv/bin to PATH

then

{% highlight bash %}
tfenv install latest
tfenv use
terraform -install-autocomplete
{% endhighlight %}

{% highlight bash %}
#!/bin/bash
set -euo pipefail
set -o xtrace
IFS=$'\n\t'

cat << EOF > templates.tf
resource "docker_container" "nexus3" {
}
resource "docker_container" "gitlab" {
}
resource "docker_container" "gitlab_runner" {
}
resource "docker_container" "docker_registry" {
}
EOF

rm -f terraform*
rm -f docker.tf

terraform init
terraform import docker_container.nexus3 $(docker inspect -f {{.ID}} nexus3)
terraform import docker_container.gitlab $(docker inspect -f {{.ID}} gitlab-gitlab-1)
terraform import docker_container.gitlab_runner $(docker inspect -f {{.ID}} gitlab-gitlab-runner-1)
terraform import docker_container.docker_registry $(docker inspect -f {{.ID}} registry_registry_1)

terraform show -no-color > docker.tf

rm templates.tf
{% endhighlight %}

currently making a gitlab backup, since gitlab is all I know I'll truly miss

that's done, haven't tried to restore from it (which means it doesn't exist, so I deserve to get bitten for not checking it)


files: main.tf
{% highlight terraform %}
terraform {
  required_providers {
    docker = {
      source = "kreuzwerker/docker"
      version = "~> 3.0.1"
    }
  }
}

provider "docker" {}
{% endhighlight %}

files: docker.tf
{% highlight terraform %}
# docker_container.docker_registry:
resource "docker_container" "docker_registry" {
    command           = [
        "/etc/docker/registry/config.yml",
    ]
    entrypoint        = [
        "/entrypoint.sh",
    ]
    env               = []
    hostname          = "f44dd396c776"
    image             = "sha256:8948869ebfeecc113ed938745ba67b634df07b4074db4a21b1c2cb619fbd95c4"
    name              = "registry_registry_1"
    network_mode      = "registry_mynet"
    restart           = "always"

    ports {
        external = 5000
        internal = 5000
        ip       = "172.16.0.22"
        protocol = "tcp"
    }
}

# docker_container.gitlab:
resource "docker_container" "gitlab" {
    command           = [
        "/assets/wrapper",
    ]
    env               = []
    hostname          = "lab.sectorfour"
    image             = "sha256:51d24e39b89c9cbb05c96bb3b07eaaebfdceb0556db56e968edd29db17a382c2"
    name              = "gitlab-gitlab-1"
    network_mode      = "gitlab_gitlab"
    restart           = "unless-stopped"

    ports {
        external = 22
        internal = 22
        ip       = "172.16.0.24"
        protocol = "tcp"
    }
    ports {
        external = 80
        internal = 80
        ip       = "172.16.0.24"
        protocol = "tcp"
    }
}

# docker_container.gitlab_runner:
resource "docker_container" "gitlab_runner" {
    command           = [
        "run",
        "--user=gitlab-runner",
        "--working-directory=/home/gitlab-runner",
    ]
    entrypoint        = [
        "/usr/bin/dumb-init",
        "/entrypoint",
    ]
    env               = []
    hostname          = "ae4673ba83ff"
    image             = "sha256:f8a0fdee90a35f339def14e8dd9edc9dd51086f3301beca0cf59f02cacb78e1b"
    name              = "gitlab-gitlab-runner-1"
    network_mode      = "gitlab_gitlab"
    restart           = "unless-stopped"

    mounts {
        read_only = false
        source    = "6ac3fcdb2042a95833cbab3ab1d87538faf87a9017707d42d34214d2e7061b23"
        target    = "/home/gitlab-runner"
        type      = "volume"
    }
}

# docker_container.nexus3:
resource "docker_container" "nexus3" {
    command           = [
        "/opt/sonatype/nexus/bin/nexus",
        "run",
    ]
    env               = []
    hostname          = "nexus.sectorfour"
    image             = "sha256:71109d76e2c70be552e7a3c95b26b7070b2e8978d71dca40cae065469e7f698a"
    name              = "nexus3"
    restart           = "always"
    user              = "nexus"
    working_dir       = "/opt/sonatype"

    ports {
        external = 80
        internal = 8081
        ip       = "172.16.0.23"
        protocol = "tcp"
    }
}
{% endhighlight %}

Now we move on to the endgame.
I created a synthetic in the UI on newrelic.com.

Now I want to import that into my terraform.
the ID here is the Entity guid from the synthetics metadata
{% highlight bash %}
terraform import newrelic_synthetics_monitor.sec7or_existence MzM5NTA4MHxTWU5USHxNT05JVE9SfDM0OTQ0YTlmLWZiYTktNDhjOC04YmE2LWJlMTZjNjVkMWRkZQ
{% endhighlight %}

