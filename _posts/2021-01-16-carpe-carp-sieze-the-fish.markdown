---
layout: post
title:  "carpe carp sieze the fish"
date:   2021-01-16 16:37:57
tags: [today, diary]
---

So yeah.  Did some dishes.  Trying to find the will to do something else.

I'm burnt out on ROTMG because of the christmas event.

I did a bit of documentation on testrunner, yay for requirements.

I need to write some code.  Playing with the tile based engine in garden seems like a good use of time.

On the music side of things, MOTU MIDI Express worked well - I can now stop / start in ableton and get clock synced playing of the internally sequenced devices.  I wish I knew why there is a latency difference, but it can be fixed in post - the only thing I don't like about that solution is that it means I can't ever play stuff live and have it actually synced.  Probably doesn't matter, it is close enough to anyone who isn't looking at the sounds in a scope.  I hope :/

for a second I thought I had a solve by adding some latency to the other channel, the problem is that it's the heartbeat tick I need to move and I'm only sending one heartbeat - I would have to send 2 on different channels in order to do it.  Tinkering continues.  I'm using the 61 key MIDI controller not being here as an excuse to not make music.  Which is stupid, I have a plethora of keyboards that I could use until it gets here.


(later)

As always, the answer lies in Datawires.  This project is important and not working to it's potential, so let's start there.

Datawires audit:
Vuetify was the last big thing that happened, need domain export / import before we can continue.

Not good.  In progress (incomplete) changes, and I don't know where I was.  Apparently in the middle of adding Import / Export.. hmm, I'm detecting a theme.

Export should export a domain at a time, as an array of objects in a .json file.  TBH I want a downloadable version as well as a select / copy / paste version.

Import is the reverse.

(later still)
So exporting should be domain at a time, meaning any paths on the domain should all be exported together.

Current system design is all schemas are always loaded to the central store, and documents are loaded on-demand by individual pages.

(days later)

ok so export works ok now, you have to select it and copy / paste but that's all I can be bothered with for now.  The important part is that after setting up schema and a bunch of documents, you can download the entire domain as a single JSON object.

{% highlight haxe %}
function print_hi(name) {
    trace("some_message");
}
  
{% endhighlight %}
