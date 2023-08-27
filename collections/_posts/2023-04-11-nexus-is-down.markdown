---
layout: post
title:  "nexus is down"
date:   2023-04-11 14:30:26
categories: site
---

Apparently thinktank is running a copy of sonatype nexus

{% highlight shell %}
ssh thinktank
docker ps
docker kill 6875
docker pull sonatype\nexus
cd deployment/gitlab
./start_nexus3.sh

yarn config set registry http://172.16.0.23/repository/npmhosted
{% endhighlight %}


