# Fall Challenge 2022: Keep Off the Grass

Contest game on a grid of scrap: players move and spawn robots to claim tiles, and build recyclers that turn tiles into resources until they become impassable grass.

- Game: https://www.codingame.com/multiplayer/bot-programming/fall-challenge-2022
- Language: Python

## Approach

Simple heuristic built around the border between my tiles and the enemy's. It spawns robots or builds recyclers to block enemies at the border when outnumbered, then moves the remaining robots to the nearest neutral or enemy border tiles.
