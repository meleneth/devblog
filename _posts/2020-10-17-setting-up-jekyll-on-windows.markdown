---
layout: post
title:  "setting up jekyll on windows"
date:   2020-10-17 22:18:32
categories: site
---

[RubyInstaller](https://rubyinstaller.org/downloads/)

Install it, and hit enter in the command prompt window that comes up.  When it asks again for choice, hit 2 and then hit enter until the box goes away.

Open a new command prompt, and run


{% highlight bash %}
gem install jekyll
{% endhighlight %}

Go to the directory you want to make your new site in, and run

{% highlight bash %}
jekyll new mysitename
{% endhighlight %}

we also want graphviz to work for graph rendering, so install jekyll-graphviz.

Edit Gemfile and insert this section
{% highlight ruby %}
group :jekyll_plugins do
  gem 'jekyll-graphviz'
end
{% endhighlight %}
and run
{% highlight bash %}
bundle install
{% endhighlight %}

We also need graphviz in the MSYS2 environment that Ruby is using, so run
{% highlight bash %}
c:/Ruby27-x64/msys64/msys2
{% endhighlight %}
and then in the command prompt window that pops up, run
{% highlight bash %}
pacman -S mingw-w64-x86_64-graphviz
{% endhighlight %}

and then hit 'y' and enter to install the needed package.

Now, you can run 
{% highlight bash %}
jekyll serve
{% endhighlight %}
to serve the site for development or
{% highlight bash %}
jekyll build
{% endhighlight %}
to compile the site in production mode.
