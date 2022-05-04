---
layout: post
title:  "rails new krypto"
date:   2021-01-10 17:48:04
tags: [ruby, software, howto]
---
Rails 6.1.1 with haml, rspec, and factorybot.

Vue.js w/coffeescript and pug

User management w/devise

Ruby on Rails is a database driven dynamic website framework.

First we install rails, via apt-get install rails

rails-6.1.1 installed.

We want to create a new Ruby  on Rails project, but omit the test suite because we like rspec
{% highlight shell %}
rails new krypto -T
cd krypto
{% endhighlight %}

to get a list of likely commands, run 
{% highlight shell %}
rails -T
{% endhighlight %}

Install Vue.js and coffeescript support into our project

{% highlight shell %}
rails webpacker:install:vue
rails webpacker:install:coffee
{% endhighlight %}

Add these lines to Gemfile
{% highlight ruby %}
gem 'haml'
gem 'haml-rails'
gem 'rspec'

froup :test, :development do
  gem 'rspec-rails', '~> 4.0.0'
end
{% endhighlight %}
and run
{% highlight ruby %}
bundle install
{% endhighlight %}

{% highlight shell %}
rails g model CryptoCurrency name:string
rails g model DataSource name:string api_key:string
rails g model DataSourceCryptoCurrency data_source:references crypto_currency:references crypto_id:string symbol:string import_enabled:boolean
rails g model HistoricalData as_of:timestamp price:float data_source_crypto_currency:references --no-timestamps
{% endhighlight %}

