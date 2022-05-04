---
layout: post
title:  "organization this is my domain"
date:   2022-03-24 12:04:14
categories: site
---
- sec7or.com - production (currently just devblog, and not deployed 'right')
- .sectorfour - home network
  - calendar.sectorfour - calendar.  With Spice.
  - clu.sectorfour - main prod cuz 3 letters
- .sectorsix - cluster (doesn't exist yet, here we are planning it)
  - fourohfour.sectorsix - 'not found' shared page, enforced by ingress
  - .service.sectorsix - service subdomain, services make requests to each other via these domains
    - login.service.sectorsix - handles the transition from 'not logged in' to 'logged in'
    - user.service.sectorsix - handles user identity details - name, email, password
    - audit.user.service.sectorsix - stores a log of user changes
    - vault.service.sectorsix - hashicorp vault
- .sectorthr333 - vonGeist sites

hosts
{% graphviz neato %}
digraph {
  "bean"
  "quorra"
  "spritebox"
  "switch"
  "ps4"
  "grid" -> "clu"
  "grid" -> "rinzler"
  "grid" -> "tyreen"
  "grid" -> "thinktank"
  "clu" -> "production"
  "rinzler" -> "development"
  "thinktank" -> "cluster"
  "tyreen" -> "database"
}
{% endgraphviz %}

cluster
{% graphviz neato %}
digraph {
  "audit.user" -> tyreen [color="green"]
  "audit.user" -> sectorsix
  calendar -> sectorfour
  login -> service
  login -> tyreen [color="green"]
  service -> sectorsix
  tyreen -> sectorfour
  user -> service
  user -> tyreen [color="green"]
  vault -> service
}
{% endgraphviz %}

user requests somepage.sectorfour, but doesn't have a cookie with s4-session-id for .sectorfour

gets redirected (with return-to) to sectorfour/login

login flow
{% graphviz %}
digraph {
  "unkown user" -> "site.sectorfour" [label = "no s4-log"]
  "site.sectorfour" -> "login.sectorfour" [color="red"]
}
{% endgraphviz %}
{% graphviz %}
digraph {
  "unkown user" -> "site.sectorfour"
  "site.sectorfour" -> "login.sectorfour"
}
{% endgraphviz %}
{% graphviz %}
digraph {
  "unkown user" -> "site.sectorfour"
  "site.sectorfour" -> "login.sectorfour"
}
{% endgraphviz %}
