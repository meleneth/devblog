---
layout: post
title:  "python virtual environments"
date:   2020-10-03 16:29:10
categories: python developers
---

The Python solution to the Multiple Libraries problem
-----------------------------------------------------
Virtual environments solve the problem of needing to run different programs that have different library version requirements.

It is best to not have python on the system path by default, so you can always be sure which exact python you are running.

Once a python virtual environment is active, installing things via pip will install into the environment.  Scripts that are installed will also be available

Create the Virtual Environment
------------------------------
Create a Python virtual environment in the MyPython directory

Python2
{% highlight bash %}
pip install virtualenv
python -m virtualenv MyPython
{% endhighlight %}

Python3
{% highlight bash %}
python -m venv MyPython
{% endhighlight %}

Activate a Python Virtual Environment
-------------------------------------
linux / bash
{% highlight bash %}
source MyPython/bin/activate
{% endhighlight %}

windows
{% highlight bash %}
MyPython\scripts\activate.bat
{% endhighlight %}


