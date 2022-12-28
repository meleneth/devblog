---
layout: post
title:  "recharge week doing cool stuff"
date:   2022-08-05 23:46:41
categories: site
---

## Todo list
1. get nexus 3 working on thinktank like gitlab is
1. get elasticsearch intregrated with gitlab
1. update gitlab to current
1. publish mobilis
1. MEL*CORP kickoff
1. MEL∘CORP

# nexus3

So currently I have no nexus integrations.
I need to figure out what network interfaces thinktank has

I seem to remember some god awful pains in this direction with SSL

let's see how far I get

so apparently you can host multi-SSL on one IP address, via SNI which is old enough to work

thinktank has 4 ip addresses, 172.16.0.20, 172.16.0.22, 172.16.0.23, 172.16.0.24

registry.sectorfour is on thinktank2
lab.sectorfour is on thinktank4


This whole thing isn't going to be finished until I have a setup where from scratch given a VM w/4 IP addresses it walks through and sets up the whole thing.
SSL key generation and integration into every config will be needed for this.

ugh.

for now I'm just trying to get nexus3 running, but the larger issue will remain

getting it running on thinktank was basically a snap (haha it's a docker joke)

I don't know if it works at all but I was able to login as admin on port 80 of thinktank so I'm going to get it configured for grid debian package updates

# gitlab

I've been moving repos around in gitlab, trying to group some stuff so I don't have such a massive amount of projects.
This breaks the repo location which will get ugly if anything recreates itself, but it'll be OK.
I did a proper gitlab backup this time and upgraded everything stepwise through the patch history as directed, and everything seems fine.

# elasticsearch
rats.  I should have researched better, the full-codebase search functionality is paywalled.

At least I upgraded my gitlab installation.
and job running is still working
and my virtualbox on my main desktop is running w/ 'hardware acceleration' and the virtualbox tools so I'm running out of excuses to not be crushing it.

Whatever crushing it means.

# mobilis

The key to shipping this is going to be cutting the featureset down to something I can ship.

Known issues:
add routes / models / things directly to rails projects doesn't work - might get cut, generate has a LOT of options
on linux, rails new generates files as root, not the running user.  This leads to a bad experience, detect linux and add stuff from https://jtreminio.com/blog/running-docker-containers-as-current-host-user/

Goals:
1. rails
1. postgresql
1. mysql
1. redis
1. kafka
1. couchdb
1. GraphQL
1. Falcon (ruby+falcon for super modern async)
1. vue.js project
1. Rack App
1. Flask App
1. Django App
1. Localstack
1. elasticsearch
1. airflow server
1. airflow project
1. airflow server
1. airflow project
1. graphviz output for service diagram




