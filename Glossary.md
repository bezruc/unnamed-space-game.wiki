# Logic

## Objects

User - email, IdP ID, logs in on the presentation page and gets authenticated against external IdP

Instance - User creates this to let Users join and organize for a Game

Game - gets created when Instance is moved to LIVE state

# Architecture

## Components

Web presentations - homepage, docs for the game, login and sign in forms

Web game - including all the game logic, uses token provided by the presentation web

API game - controlling the game logic and managing Instances