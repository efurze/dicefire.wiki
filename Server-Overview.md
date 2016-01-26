The server is all in app/gameserver.js. It's fairly simple - it just creates an engine for each game and manages the socket connections to it - but here are the features.


##### Game Creation Flow
Game creation is handled by GameManager in gamerserver.js.

A user starts a game by going to the setup page and selecting the player list. The setup page generates a game uuid and POSTs the gameId and player list to the /createGame web route, which is handled by GameManager.createGame(). CreateGame() randomizes the player order, saves the gameInfo (which just consists of playerIDs and gameId) to redis, and creates a new GameServer for that gameId. The Gameserver starts listening for incoming Websocket connections on the gameId channel. This model makes the gamestate resilient to server restarts: on startup, the GameManager looks in redis for active gameIds (they're stored in a separate key) and re-instantiates the server for each one (all gamestate is also stored in redis, so the server state can be restored).

##### Game initialization
This is all handled by the GameServer class.

On creation, the GameServer determines how many humans are supposed to play, and waits until that many WebSockets connect before starting. 'Watchers' connect to a different Socket.io path, so the server is able to distinguish between player and audience sockets. The server keeps a map of which socket IP addresses are assigned to which player, so that if a user drops out and comes back we can assign him back to the same player.

On socket connection, the following happens:

* ~~=> 'map' socket message is sent to the connecting client. This prompts the client to download the map [writing this I've realized that this message is totally unnecessary - if a game exists, it always has a map. The client should automatically download the map when it starts. This message will probably go away.]~~ Duly eliminated
* => if the game has already started, a 'state_update' message with the latest stateId is sent.

On game start, the following happens:

* every bot player in the game is assigned a random client to be run on. 
* => 'create_bot' socket message is sent out for each bot assignment.
* => 'create_human' message is sent out for each human player
* => 'state_update' message is broadcast to all sockets with the first stateId.
* => 'start_turn' message is sent to the first player.
