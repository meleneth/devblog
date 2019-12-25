---
layout: post
title:  "hey look a dusty workshop"
date:   2019-12-25 14:11:20
categories: site
---

Network status: aged, not maintained.

needs: full ansible orchestration, 'services provided' list and full dashboards.

Goals: Rip legit owned media to plex server

write a book about how to do it and publish it

Code:

Taking a look at Datawires' Vue rewrite today.  This was abandonded as 'too hard' and is central to everything else I ever plan to do, so needs to work.

Working means:
be able to define
  a domain
  multiple document types per domain
  schema

and store documents against that schema.

Domain should be directly downloadable as a .gz file.

The downloaded domain shall consist of a JSON document containing all schema information and all documents from the database that claim to conform to that schema.
Shall be timestamped.

gz file Domains should be importable

Views should be a thing, need to be able to have different pre-canned render outputs per schema


so uh, have tests that expose that functionality, and make the tests work then?
