# Spring Challenge 2023

Contest game on a hexagonal map where ant colonies place beacons to send their ants to collect eggs (more ants) and crystals (score).

- Game: https://www.codingame.com/multiplayer/bot-programming/spring-challenge-2023
- Language: C++

## Approach

Precomputes shortest paths from each base to every resource cell with Dijkstra. Each turn it targets the closest eggs and crystals, joins their routes into one chain of beacons and, with two bases, adds a route from the second base as well. The git history of this folder holds the versions I went through during the contest.
