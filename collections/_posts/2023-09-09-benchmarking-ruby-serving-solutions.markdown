---
layout: post
title:  "benchmarking ruby serving solutions"
date:   2023-09-09 21:46:44
categories: site
---
I'm kind of surprised to not have written about this already.


I want to check out Falcon

bean can run docker containers, so figure out how to run a container on bean, benchmark it from bean using docker containers running on bean.

which leaves actual network hardware out of it, which is cheating.

but I don't care.  That's fixed overhead I can't do anything about.

Async is the only way to increase the number of requests handled.

I remember having difficulty implementing and benchmarking since windows would give random pauses of 2-3 seconds and my main desktop crashes in linux at the moment.

So back to the threadripper.

found this code laying around somewhere, let's docker-ize it.

{% highlight ruby %}
#!/usr/bin/env ruby

require 'async'
require 'async/http/server'
require 'async/http/client'
require 'async/http/endpoint'
require 'async/http/protocol/response'

my_endpoint = Async::HTTP::Endpoint.parse('http://0.0.0.0:8000/')
puts "async_some_content listening on http://0.0.0.0:8000"

app = lambda do |request|
# get username from header
  some_message = "halloooo #{ request.headers['username'] }"
  Protocol::HTTP::Response[200, {}, [
    "<html><body>#{ some_message }</body></html>"
  ]]
end

server = Async::HTTP::Server.new(app, my_endpoint)

Async do |task|
  server_task = task.async do
    server.run
  end
end
{% endhighlight %}

We use some gems, so it's involve bundler
{% highlight bash %}
bundle init
bundle add async
bundle add async-http
{% endhighlight %}

Dockerfile
{% highlight Dockerfile %}
FROM ruby:latest
WORKDIR /myapp
COPY Gemfile /myapp/Gemfile
COPY Gemfile.lock /myapp/Gemfile.lock
RUN bundle install
COPY . /myapp

EXPOSE 8000

# Configure the main process to run when running the image
CMD ["ruby", "async_server.rb"]
{% endhighlight %}

docker-compose.yml
{% highlight yaml %}
---
version: '3.8'
services:
  asyncbenchmarks:
    image: meleneth/asyncbenchmarks
    build:
      context: "./"
    ports:
    - 8000:8000
{% endhighlight %}

added a docker-compose.yml to make it simple to deal with, and got a great response from

{% highlight bash %}
 curl http://172.16.0.101:8000
{% endhighlight %}

from a remote host even (!!)

{% highlight bash %}
 curl -H "username: notthemama" http://localhost:8000
{% endhighlight %}

I appear to be able to hit 295 requests per second on a single core of my threadripper 1950.  I'm calling it good there, apparently I already beat this game.
