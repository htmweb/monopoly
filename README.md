monopolylk is a text-based implementation of the classic Monopoly board game, written in C. It simulates a full game: players take turns moving around the board, buying properties, paying rent, handling random events, and managing their finances until a winner emerges.

Features

Turn-based gameplay for multiple players
Board setup and property tracking
Rent calculation loaded from an external Rent.csv file, so values can be changed without recompiling
Event handling (chance-style squares and special tiles)
Finance module for player balances, payments, and bankruptcy
Game output logged to output.txt

Structure

main.c: program entry point
game.c: core game loop and rules
board.c: board layout and squares
players.c: player state and actions
events.c: special events
finance.c: money handling
types.c / types.h: shared data structures

I have tested code in both windows and ubuntu environments.
You can also get the code from my GitHub repository.
https://github.com/htmweb/monopoly

