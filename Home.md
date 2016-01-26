Welcome to the dicefire wiki!

<https://github.com/mikeslemmer/dicefire/wiki/Client-Overview>

## Thunderdome

## User-Generated AI Submission

# Code Layout

    /app

This is where the game server lives. 

    gameserver.js

Implements the actual server. Listens for websocket connections and instantiates a new /public/js/game/engine for each new game.

    playerSocketWrapper.js implements Engine.PlayerInterface

Gameserver will create one of these for each human player in each game. It implements the engine PlayerInterface, which abstracts the notion of a player for the engine - it can either be a human or AI player. PlayerSocketWrapper turns all the engine calls into the appropriate socket messages.

    aiSocketWrapper.js implements Engine.PlayerInterface

The AI equivalent of playerSocketWrapper. Gameserver creates one of these for each AI player in each game.

# Logging Facilities

## Client

## Server

# Error Reporting
