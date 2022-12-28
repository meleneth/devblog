---
layout: post
title:  "Make Number Bigger Microservices Edition"
date:   2022-12-14 23:24:48
categories: site
---

Instances of PlayerService run a script that runs a configurable number of clients.  Each client requests a Account from AccountService, then simulates that Account playing the game.

Playing the game entails sitting connected to a lobby, 'hitting the button' whenever it 'lights up'.  This makes the lobby number bigger.  When the lobby number is bigger than the boss number, players that are still alive and connected recieve currency.

Players can spend currency for costmetics.  Owning lots of cosmetics is Cool and Everyone Wants to Do It.

All primary keys must be UUID.

## PlayerService

1. a Player is identified by a UUID, and also has a name.
1. starts a single process, that will run N accounts (config via env var)
1. No API, exists to simulate connected clients
1. For each simulated player, ask AccountService for a player http://accountservice/login
1. Ask GameService for a game, sending your User ID.  It will log you into a specific game and redirect you

## GameService

1. a Game is identified by a UUID, and also has a name.
1. a Game is multiple clients taking turns incrementing a value.  When the value is higher than the game value, a winner is declared everyone gets currency and the game is destroyed.

## AchievementService

Provides API to be called by GameService whenever a player makes progress on an achievement

## EquipmentService

unknown

# Progress

I'm about to run mobilis and create the initial skeleton.  Every service is a Rack app to start out with, and a single Redis server will hold everything.  I plan on refactoring this later as it becomes clear what the actual services should be, but I'm not really going to learn anything until I'm hacking so here goes.

Time passes.  It does that.

Now I have redis storage of users and game service supports /game and anything else.  Game is for POSTing a game UUID to, which will Make Number Bigger and do other actions if you get a zero from DECR the game ID counter.  Except it doesn't do that yet

because Games cannot be Created.

When to Create a Game: When there are no Games to Join

check the key game:open - it's a list of open games that are accepting users.  If the list is empty, make a new game and use that uuid instead.

To create a game
generate a monster name - it has 3 parts (heroes have 2 parts)

game:players:{game_uuid} - list of user uuid's of current players

game#{game_uuid}user#{game_uuid} - time player last make_number_bigger

game:number#{game_uuid} - Number.  we're technically deincrmenting it for a game of Make Number Smaller, but uh move along

game:slots#{game_uuid} - how many game slots are open for joining


game:
  check time.  if > 1s has passed, Make Number Bigger.  Store time.  Return counter.

Time passes.

So now there are only a few bugs.

Rather than attempting to trace and fix, I'm going to alter the paradigm and make failure cases self heal.

Starting with games auto expiring when idle.

Moar time passes.

17 player instances are now working with accountservice, gameservice, and bigboard to run a functioning system.

Sometimes bugs happen.  Idle games are reaped.  This is done w/Redis Expire keys on the game number.



{% highlight bash %}
{% endhighlight %}


{% graphviz neato %}
digraph {
node [shape=circle, style=filled];
GameRedis [color="red"];
BigBoard [color="blue"];
BigBoard -> GameService [color="green"];
GameService -> AchievementService
GameService -> EquipmentService
GameService -> GameRedis [color="red"];
AccountService -> GameRedis [color="red"];
PlayerService -> GameService [color="green"];
PlayerService -> AccountService [color="green"];
PlayerService -> AchievementService
PlayerService -> EquipmentService
}
{% endgraphviz %}
