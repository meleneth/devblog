---
layout: post
title:  "today in my life"
date:   2022-02-19 18:57:00
categories: site
---
{% highlight ruby %}
{% endhighlight %}

I installed Rust today.

I used Rocket to build the example webserver app to having something close to bare metal to benchmark using ab.exe to set a baseline of 'anything works'.

Then I used Taurus, with the command

{% highlight bash %}
docker run -it blazemeter/taurus http://172.16.0.183:80/
{% endhighlight %}

The reason I did this was because I had written an API server in python using FastAPI, put it in Docker, then tried to benchmark that with Taurus and it fell over badly.  Less than 1% requests able to be completed, they start at 100% but then the server falls over.

Many upgrades, hems, haws, and trying various things later the problem solved itself.

	03:10:58 INFO: Shutting down...
	03:10:58 INFO: Post-processing...
	03:10:58 INFO: Test duration: 0:02:02
	03:10:58 INFO: Samples count: 18398, 4.48% failures
	03:10:58 INFO: Average times: total 0.227, latency 0.003, connect 0.224
	03:10:58 INFO: Percentiles:
	+---------------+---------------+
	| Percentile, % | Resp. Time, s |
	+---------------+---------------+
	|           0.0 |         0.002 |
	|          50.0 |         0.003 |
	|          90.0 |         0.005 |
	|          95.0 |         0.015 |
	|          99.0 |         5.004 |
	|          99.9 |         5.004 |
	|         100.0 |         5.064 |
	+---------------+---------------+
	03:10:58 INFO: Request label stats:
	+-------------------------+--------+--------+--------+-------------------------------------------------------------------------------------------------+
	| label                   | status |   succ | avg_rt | error                                                                                           |
	+-------------------------+--------+--------+--------+-------------------------------------------------------------------------------------------------+
	| http://172.16.0.183:80/ |  FAIL  | 95.52% |  0.227 | Non HTTP response message: Socket closed                                                        |
	|                         |        |        |        | Non HTTP response message: Connect to 172.16.0.183:80 [/172.16.0.183] failed: connect timed out |
	+-------------------------+--------+--------+--------+-------------------------------------------------------------------------------------------------+
	03:10:58 INFO: Artifacts dir: /tmp/artifacts
	03:10:58 INFO: Done performing with code: 0
