# Code Royale

A queen builds structures on sites around the map and trains units to destroy the enemy queen.

- Game: https://www.codingame.com/multiplayer/bot-programming/code-royale
- Language: Python

## Approach

Simple heuristic: the queen claims sites with one archer barracks and otherwise knight barracks until half the sites are built, then stays between the archer barracks or retreats home when hurt. Gold goes to archers first, then knights.
