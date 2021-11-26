---
layout: post
title:  Vue.js
date:   2021-11-21 15:59:11
categories: Guides Vue
location: /Vue/vue/
---

Vue.js is amazing.

open Explorer and "git bash here"

{% highlight bash %}
yarn global add @vue/cli
{% endhighlight %}

{% highlight bash %}
vue create my-new-project-name
{% endhighlight %}

I like [Vue 3] stylus, babel, router, vuex, unit-mocha

{% highlight bash %}
vue add coffeescript
vue add pug
vue add lodash
vue add tailwind
{% endhighlight %}

tailwindui uses some extra assets
{% highlight bash %}
yarn add @headlessui/vue
yarn add @vue-hero-icons/outline
yarn add @heroicons/vue
{% endhighlight %}


{% highlight vue %}
<template lang="pug">
h1 {{ pageTitle }}
p.some_class It was a day!
</template>
<script lang="coffee">
import { ref } from 'vue'
import { mapState, mapActions, mapGetters } from 'vuex'

# @ is an alias to /src
import HelloWorld from '@/components/HelloWorld.vue'

export default
  name: 'App',
  components: {
    HelloWorld
  }
  computed:
    pageTitle: ->
      @$route.meta
      "PageTitle - #{@$route.meta.name}"
</script>
<style>
</style>
{% endhighlight %}
