---
layout: post
title:  Deploying All the Things
date:   2021-11-29 03:13:11
---
This is about deploying multiple sites via docker containers.

Back in the day, it was common to run multiple websites using the same webserver.  This was great until installing a new website broke one of your old ones.

Now it is common to containerize each website, running a separate webserver process for each one.  This comes with the problem that only one process can listen to a particular IP address and port combination.  To solve this, a reverse web proxy server is used to map the locations via hostnames and web url fragments to particular IP addresses and ports.

Each site needs it's own one (or more) Docker containers, and we will run an additional container in the front to reverse proxy all the sites.  Everything will be managed via docker-compose.

For purposes of this article, we are using the docker username of someuser.  You'll want to adjust all command lines and configurations for your Docker user.

# Dockerising a simple nodejs website - bluemoon
## Dockerfile
This goes in the root of your project, at the same level as package.json

This setup will use a multi-stage build, meaning it builds the web content using one docker container, and then copies the built files to another docker container that has just the webserver (and no NodeJS) to actually serve the site.  It does this in a slightly tricky fashion (copying just the package.json as a first step) in order to use Docker's built in cache - you should only have to install the node packages again if you install a new dependancy.
### Dockerfile
{% highlight Docker %}
# build environment
FROM node:14.17.6-bullseye as build
WORKDIR /app
RUN apt-get install python3
COPY package.json package.json
RUN yarn
COPY . .
RUN yarn build

# production environment
FROM nginx:latest
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx/nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
{% endhighlight %}

## nginx config file
### nginx/nginx.conf
{% highlight nginx %}
server {
    listen       80;
    listen  [::]:80;
    server_name  bluemoon;

    #access_log  /var/log/nginx/host.access.log  main;

    location / {
        root   /usr/share/nginx/html;
        index  index.html index.htm;
    }

    #error_page  404              /404.html;

    # redirect server error pages to the static page /50x.html
    #
    error_page   500 502 503 504  /50x.html;
    location = /50x.html {
        root   /usr/share/nginx/html;
    }
}
{% endhighlight %}
## build command
{% highlight shell %}
docker build . -t someuser/bluemoon
{% endhighlight %}
## run command
{% highlight shell %}
docker run -d -p 80:80 someuser/bluemoon
{% endhighlight %}

# Dockerising a simple Ruby on Rails website - rockit
## Dockerfile
### Dockerfile
{% highlight Docker %}
FROM phusion/passenger-full:latest
RUN mkdir -p /home/app/rockit
RUN chown app:app /home/app/rockit
WORKDIR /home/app/rockit
COPY ./rockit/package.json ./package.json
RUN chown app:app ./package.json
RUN npm install -g yarn
RUN gem install ffi -v 1.15.3
RUN su -c "yarn install" app
COPY ./rockit/Gemfile ./Gemfile
RUN chown app:app Gemfile  yarn.lock
RUN su -c "bundle install" app
COPY --chown=app:app ./rockit .
RUN su -c "git checkout -- ." app
RUN bash -lc 'rvm --default use ruby-3.0.2'
RUN su -c 'SECRET_KEY_BASE=`bin/rake secret` RAILS_ENV=production ./bin/rails assets:precompile' app
RUN rm -f /etc/service/nginx/down
copy --chown=root:root ./rockit.conf /etc/nginx/sites-enabled/rockit.conf
EXPOSE 80
{% endhighlight %}
## nginx config file
### rockit/nginx.conf
{% highlight nginx %}
server {
    listen 80;
    server_name localhost;
    root /home/app/rockit/public;

    # The following deploys your Ruby/Python/Node.js/Meteor app on Passenger.

    # Not familiar with Passenger, and used (G)Unicorn/Thin/Puma/pure Node before?
    # Yes, this is all you need to deploy on Passenger! All the reverse proxying,
    # socket setup, process management, etc are all taken care automatically for
    # you! Learn more at https://www.phusionpassenger.com/.
    passenger_enabled on;
    passenger_user app;
    passenger_app_env production;

    passenger_friendly_error_pages on;

    passenger_ruby /usr/bin/ruby3.0;
}
{% endhighlight %}

FIXME rest of content
## build command
# The Reverse Proxy Server
## Dockerfile
## nginx config file
## build command
