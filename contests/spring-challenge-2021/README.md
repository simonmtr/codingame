# Spring Challenge 2021

Contest game on a hexagonal board: players grow trees through several sizes and use sun points to seed, grow and harvest them for score.

- Game: https://www.codingame.com/multiplayer/bot-programming/spring-challenge-2021
- Language: Java

## Approach

Simple heuristic. Each turn it completes a fully grown tree once few days are left, otherwise seeds next to a mid-sized tree or grows the largest tree it can, and waits when nothing is affordable.
