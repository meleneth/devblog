---
layout: post
title:  "Coelacanth"
date:   2020-10-03 02:51:16
categories: site
---
{% graphviz neato %}
digraph {
  node [shape=circle, style=filled];
  ListenPort12393 [shape=square, color=blue];
  ListenPort12420 [shape=square, color=blue];
  ListenPort12393 -> CentralDispatch;
  ListenPort12420 -> RoomServer;
  RoomServer -> ListenPort12393;
  WorldServer -> ListenPort12393;
  HeartBeatServer -> ListenPort12393;
  HeartBeatServer -> CentralDispatch [color=green];
  PlayerMelX -> ListenPort12420;
  PlayerzYz -> ListenPort12420;
  PlayerDocVentur -> ListenPort12420;
}
{% endgraphviz %}

{% highlight c++ %}
CentralDispatchMachine* client_for_listener(UDPSocket &listener) {
  for (auto client : clients) {
    if ( client->socket.remoteaddr.sin_port == listener.remoteaddr.sin_port ) {
      return client;
    }
  }
  //LOG(INFO) << "[cDp] adding new client";
  auto client = new CentralDispatchMachine(&listener);
  clients.push_back(client);
  return client;
}
{% endhighlight %}



{% highlight c++ %}
void entry_central_dispatch() {
  UDPSocket listener;
  listener.listen(CENTRAL_DISPATCH_PORT);
  LOG(INFO) << "[cDp] Listening on port " << CENTRAL_DISPATCH_PORT;

  start_world_server("USWest2");

  while(1) {
    listener.recv();

    auto client = client_for_listener(listener);
    client->parse_packet(listener.buffer, clients);
  }
}
{% endhighlight %}
