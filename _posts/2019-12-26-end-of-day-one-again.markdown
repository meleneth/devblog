---
layout: post
title:  "end of day one. again."
date:   2019-12-26 00:08:59
categories: site
---
So I got a VM installed with latest debian buster by hand from scratch installed from net .iso and all on my main machine.

This is notable for fast native x-windows that has terminology-1.6.0 working.  Tabbed terms linux FTW.

Along with this I flatlined and updated and restarted the nexus3 docker image.  When I wasn't blocking it from working it was really easy.  The VM uses it to download packages from.  Everything else should follow.

The way out is going to be by rebuilding the network without it ever going down, with new VM's coming built 'the right way' until eventually the old VM's are decommisioned.

Blog posting is currently not a thing but I am writing content as if it is working.  It will be entertaining to see how long it takes me to fix it and how much content will be generated in the meantime.  I should be including graphical examples in this blog, content at this level is lacking.

I think where I've been stuck on that journey historically is it seems awkward to iterate on the list of known machines from within ansible.

This is needed because for i.e. DNS file creation (?GIT?) we need to look at the list of machines
and what about machines that exist but are not ansible controlled?

but hey that's a great reason to never do anything right?

so from now on, we set targets and we knock them down.  

Because knocking down targets is what we do.


