---
layout: post
title:  "and here we go off to the races with docker"
date:   2021-02-22 00:17:53
categories: site
---

I've liked Ansible and vagrant for a very long time, but i've been sleeping on Docker.  No more.
Keeping servers built has reached a boilover point, so here comes with containerization of my home serving environment.  Viva la revolucion.


Installing docker on my windows desktop because it said I could.

A couple of reboots and running a couple of command lines later I can build linux docker images and run them from the windows command line.  I should document those here.

Really Useful Docker Commands

(https://github.com/phusion/passenger-docker)[Passenger Docker] has been amazing.

Build a docker image w/implied existance of Dockerfile.  Tag it with username/imagename
{% highlight batch %}
docker build . -t meleneth/kryptoserver
{% endhighlight %}

Run a docker container detached, and map all the network ports that are exported
{% highlight batch %}
docker run -dP meleneth/kryptoserver
{% endhighlight %}

{% highlight batch %}
docker ps
{% endhighlight %}

The most interesting thing I found is that it's worth it to contort yourself in the Dockerfile to arrange files to appear on the filesystem in a temporaly sorted manner.  This is a complicated way of saying that files that change often should appear last in the Dockerfile.

* Packages
* Frameworks and Libraries (package.json, Gemfile)
* Source Code

Doing this will allow you to use docker's cache of the steps of your build, keeping the docker build process fast.

Pretty good results with that so far, now we're on Rails issues re: SECRET\_KEY.

TIME PASSES

having trouble getting the site to come up.  Almost lost my database, but after recompiling old postgres and doing a pg\_dumpall we now have all the data migrated to PosgreSQL 11.

A LOT OF TIME PASSES

so now it's like .. 9 months later.

I've gotten this working very well, and have deployed all my sites in docker containers and have a nginx reverse proxy in front of them.  I suspect I'm doing it slight wrong still, since the individual sites are accessable via port numbers still, but whatever.

I'm using my paid docker account to store my images, because that simplified deployment a lot. (By design, I'm sure)




