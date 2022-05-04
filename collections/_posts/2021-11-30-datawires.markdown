---
layout: post
title:  Datawires
date:   2021-11-30 01:08:11
---
# Datawires

Datawires is the name of a technology platform.  It is based around structured data collections that utilize schemas for dynamic editing interfaces and being able to implement solutions with little to no code.

Built on open standards for maximum velocity.

1. pouchdb - document oriented database, capable of being run in a browser, and syncing with couchdb
1. couchdb - standalone document oriented database
1. JSON Schema - a way of specifying what fields and allowed values documents will conform to.  Machine checkable.
1. Vue.js - dynamic, data driven website framework

It is implemented as a family of NPM packages. (This aspirational, FIXME)

datawires - data wrangling library
datawires-ui - vue.js data driven rendering of datawires documents and views

This whole package is basically a love letter to JSON schema.  Being able to define schema, then create documents that conform to those schema is the thing.  Being able to create views (i.e. user interface) directly from the schemas and documents and project different documents through the view is core technology.

Multiple schemas in the same domain are said to be related to each other.  The library can use pouchdb, but it can also read just a parsed .json of schemas, documents, and other metadata (i.e. views).  Need to figure out if this uses pouchdb as well.

Initial design is you are expected to be able to keep all of your currently accessed domains in your working set or RAM.

FIXME example code
{% highlight vue %}
{% endhighlight %}
