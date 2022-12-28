---
layout: post
title:  "im stuck so im here talking about it"
date:   2022-11-25 12:27:20
categories: site
---
Hello Rubber Duck!

So for datawires I'm making some tech called DataView.  Basically the idea is, if you give me JSON object I'll render it as a UI.  The JSON object must conform to a specific schema, but I've also provided Builder classes that construct the JSON for you easily.

This is so I can create dynamic interfaces without having to make all the HTML myself.  The keyword here is dynamic - I need this to be data driven.  If I was just going to wrap Tailwind classes on some prebuilt Vue.js components this would all be fairly trivial - but since I'm making an app to let people edit 'arbitrary' data I don't have the luxery of knowing what my UI's look like ahead of time.

Since I already have the dynamic need, I'm starting there and implementing even the static UI in it.

The problem is when you create a builder, you are instantiating a tag.  The builder needs to be able to start from nothing and create - but this works badly for form elements in particular.  I don't want DynamicFormBuilder to neccisarily have a form tag - I don't need it when I'm building pure-JS forms, and the related issue of if I get a div just because I'm using a builder is gnarly.

for the Form case, I needed to add this set of tags:

  label
  mt-1
    input

There is no 'container' tag here, I'm just adding stuff.  The current renderer can't handle this, because it's expecting the entry of a DataView.  Maybe the fix here is to make a DataTags renderer that only does the children?
