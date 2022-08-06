---
layout: post
title:  "pi cluster continues"
date:   2022-06-11 00:05:22
categories: site
---
It's been 9 months since I've touched this project, so of course it has to be done tonight.
{% highlight shell %}
echo what about s\_f
{% endhighlight %}

{% highlight shell %}
passwd
sudo apt-get update
sudo apt-get dist-upgrade
sudo apt install -y docker.io
{% endhighlight %}
how about now brown cow
some text here?

{% highlight shell %}
sudo sed -i '$ s/$/ cgroup\_enable=cpuset cgroup\_enable=memory cgroup\_memory=1 swapaccount=1/' /boot/cmdline.txt
{% endhighlight %}
# on master
{% highlight shell %}
curl -sfL https://get.k3s.io | K3S\_KUBECONFIG\_MODE="644" sh -s 
cat /var/lib/rancher/k3s/server/node-token
{% endhighlight %}
# on compute
{% highlight shell %}
curl -sfL https://get.k3s.io | K3S\_TOKEN="K10c95cdf40b643f2ec0b5b60de7e479c9d46dcee6530d3657b21598a53ff91ee42::server:d3fb3a97b5c9c92286edce5e1361eec6" K3S\_URL="https://172.16.0.201:6443" K3S\_NODE\_NAME="pillbox2" sh -
{% endhighlight %}


{% highlight shell %}
sudo cat &gt; /etc/docker/daemon.json &lt;&lt;FIN
{
  "exec-opts": ["native.cgroupdriver=systemd"],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m"
  },
  "storage-driver": "overlay2"
}
FIN
{% endhighlight %}
