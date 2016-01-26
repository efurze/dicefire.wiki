# Code Layout

#####app/

This is where the game server lives. 

######gameserver.js

Implements the actual server. Listens for websocket connections and instantiates a new [engine](https://github.com/mikeslemmer/dicefire/blob/master/public/js/game/engine.js) for each new game.

######playerSocketWrapper.js

Gameserver will create one of these for each human player in each game. It implements the engine PlayerInterface, which abstracts the notion of a player for the engine - it can either be a human or AI player. PlayerSocketWrapper turns all the engine calls into the appropriate socket messages.

######aiSocketWrapper.js

The AI equivalent of playerSocketWrapper. Gameserver creates one of these for each AI player in each game.

#####controllers/

Handles the various web routes. They're sort of arbitrarily divided. UserAI.js handles most of the AI stuff (like code submission). Game.js handles most of everything else. 

#####lib/

Server utilities.

######logger.js

Server logger. Echoes to console and saves to Redis.

######rater.js

Implements the Elo rating algorithm

#####public/js/

All the client code

#####public/js/game/

This is all the core game code. If you don't care about UI or user interaction - and initialized Engine with some Bots from the ai/ directory - everything needed to create and run a game is in this dir.

#####public/js/ai/

Different bot AI's. This has nothing to do with user-submitted AI's. These are just the bots that the user can choose to play against in a normal game.

#####public/js/network/

Used by Client and Gameserver. WebSocket wrapper and message definitions.

#####views/

All the web stuff. 

#####views/ai/

Pages associated with user-submitted AIs:

*AI Leaderboard (ai_list.hbs)

*AI info (ai_detail.hbs)

*AI submission (submit.hbs)

*test.hbs: the user can test out a submitted AI (play a game against it) before actually submitting. This page sets that up.

*play.hbs: submitted AI's have a "play against this AI" link in their detail page that lets users play 1-on-1 against that AI. This page loads that game.