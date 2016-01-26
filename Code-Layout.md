# Code Layout

#####/app

This is where the game server lives. 

######gameserver.js

Implements the actual server. Listens for websocket connections and instantiates a new /public/js/game/engine for each new game.

######playerSocketWrapper.js

Gameserver will create one of these for each human player in each game. It implements the engine PlayerInterface, which abstracts the notion of a player for the engine - it can either be a human or AI player. PlayerSocketWrapper turns all the engine calls into the appropriate socket messages.

######aiSocketWrapper.js

The AI equivalent of playerSocketWrapper. Gameserver creates one of these for each AI player in each game.

#####/controllers

Handles the various web routes. They're sort of arbitrarily allocated. UserAI.js handles most of the AI stuff (like code submission). Game.js handles most of everything else. 

#####/lib

Server utilities.

######logger.js

Server logger. Echoes to console and saves to Redis.

######rater.js

Implements the Elo rating algorithm

#####/public/js

All the client code

#####/views

All the web stuff. 