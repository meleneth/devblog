---
layout: post
title:  "first steps with pinia and typescript powered vue"
date:   2023-07-14 20:58:59
categories: site
---

* created a new project named rails-model-designer
{% highlight bash %}
npm init vite
{% endhighlight %}

* created a git repo
{% highlight bash %}
cd rails-model-designer
git init
git add .
git commit -m "Initial files generated with npm init vite for rails-model-designer"
{% endhighlight %}

* added pinia
{% highlight bash %}
npm install pinia
git add package.json package-lock.json
git commit -m "Add pinia for state management"
{% endhighlight %}

* added pug
*
{% highlight bash %}
npm install pug
git add package.json package-lock.json
git commit -m "Add pug for lighter templates"
{% endhighlight %}


Find me in /home/meleneth/Documents/devblog/collections/_posts/2023-07-14-first-steps-with-pinia-and-typescript-powered-vue.markdown

Jekyll also offers powerful support for code snippets:

{% highlight ruby %}
def print_hi(name)
  puts "Hi, first steps with pinia and typescript powered vue"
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
