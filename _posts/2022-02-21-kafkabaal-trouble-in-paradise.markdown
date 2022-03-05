---
layout: post
title:  "kafkabaal trouble in paradise"
date:   2022-02-21 13:16:00
categories: site
---
So it's been a struggle.

Kafka seems to be working, but I can't get my python api to talk to it.

Answer was I was connecting to the wrong port.  It runs a listener on the broker interface on port 29092.

WTB my weekend back

So that puts as at:

- FastAPI server w/HTML and uvicorn running inside a docker container
- kafka server running inside docker

and needing

- GraphQL around individual python json api's
- GraphQL combining multiple results into one result set

although I suppose it would be nice to get the python api part actually working with kafka.. should be simple now that the scripts work.

pulling the config from env vars would be good too
