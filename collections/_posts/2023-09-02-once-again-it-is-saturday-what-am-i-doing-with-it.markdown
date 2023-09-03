---
layout: post
title:  "once again it is saturday. What am I doing with it"
date:   2023-09-02 13:13:18
categories: site
---
Got gitlab working for Spectraphonic last night.  Local hosted gitlab in a docker container with a docker container runner running tasks via docker images is next level shit.  Things sometimes working via IPv6 was masking the fact it had no default gateway configured.  Cest la vie. (la vie).

Or old news, tech being what it is.

So that still leaves me trying to figure out what progress looks like today.

# mobilis is broken.  The current released version doesn't work on linux to create a rails project, nor does it allow you to create a rack project at all.
# mel-minion is unreleased.  This is annoying when trying to show off to Spectraphonic.
# New Relic is still costing me too much money.  I am only infrastructure monitoring on an active basis, it shouldn't cost me $$ out of pocket.  Something needs tuned.
# Game engine stuff needs written.
# WorldBuilder - is this named yet?  This should be a native-datawires app for building up a db of world objects
# design docs for active designs - this should be on the wiki
## xenophobe XXX smash TV XXX rotmg
## hack the planet
# vue is starting to feel good again, even in typescript.
# an in-depth test script of timeouts and benchmarks for network requests to a known-10 second latency endpoint
# bis-firststanza - I would like to have the idle MMO version of this grinding away, it's not yet.
# do I have capabilities system in place?
# calendar is still wildly under-done

It's 1:30.  Groceries will be here soon.  Bladerunner 2049 is on.
now it's 1:40.  Still sitting here.

bis-firststanza it is.  First a audit to see where it is, then progress.

ah, I remember why I'm stuck.  Damage math is hard, which is funny because this actual problem is why I asked Bismar for help in the first place, and he did a bunch of stuff and left me to solve the problem.  Sigh.

so now it's just a matter of writing some tests and defining how I want things to work.  I will eventually want to render out some grids of what the combat values work out to, but for now brute force should be fine.  If I make the numbers big enough they should be understandable, and I can trust math to keep working no matter the scale of what the values end up being.  For future me, yes, I see you laughing.

it's a good thing testing is easy or this would be annoying.

so let's see what the [docs](https://docs.google.com/document/d/10it9l9-Y8YF1YfH3uisyu_euvNA5FluGGSvGHieOxXM/edit#heading=h.cacsi8i6th47) actually say.  

ok, there is more in here than I'm giving credit for.  Still doesn't have the absolute basics in it, but there are some details I can start writing tests around.

Made some changes.  Factories got better, can actually create a mage_boss now.  Damage calculations should be starting any second now.  new classes and specs are sprouting, we'll see which ones stay relevant.

Now it's the next day.  Damage calculations with an active buff actually work.  Aside from the kitchen sink flooding w/Cream of Wheat last night (thanks neighbors!) I'm pretty happy with progress last night.
