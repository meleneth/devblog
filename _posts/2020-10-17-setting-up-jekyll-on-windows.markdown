---
layout: post
title:  "setting up jekyll on windows"
date:   2020-10-17 22:18:32
categories: site
---
{% graphviz neato %}
digraph {
  node [shape=square, style=filled];
  AudioInterface [fillcolor=red];
  PC [fillcolor=brown];
  TR8S [fillcolor=blue];
  MC707 [fillcolor=blue];
  PC -> AudioInterface [label=USB];
  PC -> TR8S [label=USB];
  MC707 -> AudioInterface [label=TS, color=red];
  TR8S -> AudioInterface [label=TS, color=red];
  AudioInterface -> MC707 [label=MIDI];
}
{% endgraphviz %}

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

I like this ruby script for making a new post.
{% highlight ruby %}
#!/usr/bin/env ruby

require 'pathname'

def blog_path
  path = Pathname.getwd.expand_path

  while path.to_s != "/"
    return path if File.exist? path.join "_config.yml"
    path = path.dirname
  end
end

def posts_path
  blog_path.join '_posts'
end

def normalized_filename(filename)
  normalized = filename.downcase
  normalized.gsub! /[^a-z]+/, '-'
  normalized.gsub! /^\-*/, ''
  normalized.gsub! /\-*$/, ''
  return normalized
end

def post_filename(name, date)
  posts_path.join "#{date.strftime('%Y-%m-%d')}-#{normalized_filename(name)}.markdown"
end

def post_content(name, categories, date)
return <<HERE
---
layout: post
title:  "#{name}"
date:   #{date.strftime('%Y-%m-%d %H:%M:%S')}
categories: #{categories}
---
Find me in #{post_filename(name, date)}

Jekyll also offers powerful support for code snippets:

{% highlight ruby %}
def print_hi(name)
  puts "Hi, #{name}"
end
print_hi('Tom')
#=> prints 'Hi, Tom' to STDOUT.
{% endhighlight %}
HERE
end

post_name = ARGV.join ' '

puts normalized_filename post_name
date = Time.now
File.open(post_filename(post_name, date), "a") do |f|
  f.write post_content post_name, "site", date
end

puts "Generated content in"
puts "vim #{post_filename post_name, date}"

{% endhighlight %}
