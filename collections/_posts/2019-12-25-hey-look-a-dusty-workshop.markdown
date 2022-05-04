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

my LDAP server isn't working.  My 9001 userid is showing as 9001.

I can't even compile the blog because clu ruby / jekyll is hosed.  I don't want to spend time maintaining 'the wrong way to to do things'

I can't update my machines because they are using the docker image that I don't have full control of for Nexus.

Need to deprecate all current filestores. and systems.

Need to reformat / reconfigure all machines from scratch.

Need to have clients configured with a 'root certificate' that allows us to do full 100% https internally. (DOCUMENT THIS)

I am using an old version of Passenger for production.

I also built my webserver by hand.

I don't have a repo somewhere that says 'which projects get deployed where with what configuration'

this is all 20x worse on sec7or.com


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

getting started

so apparently why I abandonded the project is because of what Vue.js considers to be 'unsafe keys'.

This lead me to create a escape / unescape set of functions that I wasn't happy with, hence I abandoned the project until that major detail has been solved.

The core of the issue is the couchdb $ref and $id fields are not allowed by vuejs objects.  Upon further reflection, I might be OK with this - it will require a redo of the gui element code for the specific pieces, but shouldn't be too bad.  I think the worse part is that the encode / decode functions are the only real tested parts of the codebase as it stands, so excising the only tests that exist hurts.

It feels like will need onChange magic on every field to make it work, which is daunting.  Needed because vue can't access the object, meaning we need to copy the value to where it belongs everytime the wrapper object for the UI gets updated.  This all feels *very* anti-pattern when talking about vue interaction and why to do things in vue in the first place.  I think at this level it feels worth it, although the real bar is 'how much pain will the client programs feel' - which I think will be directly applicable for *every* vuejs program that uses pouchdb / couchdb.

PouchDB, CouchDB, and Vue.js are all incredibly valuable when evaluated independantly.  The proper working blend of the 3 will unlock massive productivity when appropriatley showcased.

Cases where it matters:
Creating an object
  
Modifying an object
  $obj is not valid for direct access in Vue.  Cannot be stored and directly accessed.  We don't want it to be reactive, because that will kill the fields we care about.
  Let's write some unit tests to prove we understand this behaviour.
Saving an object


OH! OH! 

and I never implemented the escape functioanlity, I wrote a unit test faked the test and stopped.

_ is not allowed by (and required by at the same time, nice) for couchdb.
$ is not allowed by Vue.js

so of course the test I've writtten doesn't test what they actually are for real but some made up syntax..

apparently the vue rewrite is currently using a un-modified copy of the live database.  I think it's unmodified anyways.  Not Good.

(time passes)

so now I've rewritten the unit tests and actually written the implementation for some level of escaping.  It's not recursive yet, but the base idea works out ok.  No idea if the marshalling format is good enough, but it's the one we're starting with.

The whole point of datawires is to make collections of data that follow a schema, because of such things are good systems made.

Need to spec all behaviour and implement enough of the system to make data sets for common things.

I wonder how HAXE loads JSON?
