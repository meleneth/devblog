---
layout: post
title:  "interactive season episode renamer"
date:   2020-10-17 22:13:30
categories: site
---

{% graphviz neato %}
digraph {
  node [shape=circle, style=filled];
  Tools -> SourceControl
  SourceControl -> git
  Tools -> Editor
	Tools -> Databases
	Tools -> ContinuousIntegration
	Tools -> Documentation
	Documentation -> Sphinx
	Documentation -> LaTeX
	ContinuousIntegration -> Jenkins
	ContinuousIntegration -> TeamCity
	ContinuousIntegration -> Ansible
	Databases -> CouchDB
	Databases -> PostgreSQL
	Databases -> Redis
  Editor -> Vim
  Editor -> Atom
  Languages -> Ruby
  Languages -> Python
  Languages -> Javascript
  Languages -> Coffeescript
  Languages -> Cplusplus
}
{% endgraphviz %}


{% highlight python %}
def foo(bar):
  pass
{% endhighlight %}
