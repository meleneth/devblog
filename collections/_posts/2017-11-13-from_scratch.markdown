---
layout: post
title:  From Scratch - Full Setup
date:   2017-11-13 20:57:11
categories: Guides
location: /Guides/from-scratch-full-setup/
---

Goal: Build a functioning, modern network with support for dev, live, and infrastructure

features: xen, ansible, gitlab (with full code search), nexus (package cache and internal mirror), LDAP(unsolved), file shares via samba, web serving via apache + passenger, DNS, DHCP, Jenkins for CI

Setting the stage

In order to develop the first ansible playbook, we're starting with virtual machines running on virtualbox on a desktop.  When the configuration works, we will use it to build the actual production infrastructure.

Dev environments should come with full vagrant setups of all involved machines.

I'm not doing that because writing this guidebook is what I'm doing instead.

download gentoo install iso and debian install iso.

make a new vm for gentoo.  This is our VM server prototype.
make a new vm for debian.  This is our ansible command server.  16 gigs of disk, 4 gigs of ram

Both VM's should be using bridged networking (neccesary so they can talk to each other)

install debian VM.  Install graphical environment of choice.

{% highlight bash %}
su -c  apt-get install python3 vim python3-pip sudo
{% endhighlight %}



