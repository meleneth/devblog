---
layout: post
title:  "gems and docker and build issues (oh, my)"
date:   2022-12-27 22:29:08
categories: site
---

## Naming

for internal gems, namespace them so that you will be able to keep track of them.

https://guides.rubygems.org/name-your-gem/

for us, I'm making a gem named mel-mnbme which will be included via require 'mel/mnmbe' and defines Mel::MNBME namespace with various utility classes

{% highlight shell %}
bundle gem mel-mnbme
{% endhighlight %}

After editing the metadata in the gemspec, we are able to install our gem

{% highlight shell %}
rake install
{% endhighlight %}

Normal development activities are possible now, writing tests with rspec syntax and 

{% highlight shell %}
rake spec
{% endhighlight %}


To build a .gem package, run 
{% highlight shell %}
rake build
{% endhighlight %}
and the .gem file will be built in the pkg directory.

apropos of nothing, 
{% highlight shell %}
inxi --full --verbosity=7 --filter --no-host
{% endhighlight %}

for a great time
