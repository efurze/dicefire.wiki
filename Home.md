Welcome to the dicefire wiki!

# Architecture Overview

There are 2 different playing modes ('individual' or 'ladder' game in the website navbar) that are architected very differently. In the individual game, everything runs standalone in the browser - the only time it contacts the server is to report an error. In the other version, the game engine runs on the server (/app/gameserver.js) and the client just renders the state, transmits user input back to the server, and runs the AIs.

## Standalone (Individual) Client
Files of note:
* views/index.hbs [main html page containing the game client. should probably be renamed]
* public/js/app/game.js [actual client]
* Basically everything else under public/js/ that's not in app/

Game.js is essentially just a shell that initializes the game engine and connects it to the ui controllers and the renderer.

## Client-Server (Ladder) Client

## Thunderdome

## User-Generated AI Submission

# Code Layout

# Logging Facilities

## Client

## Server

# Error Reporting
