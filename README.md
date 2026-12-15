<h1 align="center">🎲 monopolylk</h1>

<p align="center">
  <em>The classic Monopoly board game, played right in your terminal.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/language-C-blue?logo=c&logoColor=white" alt="C">
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20Ubuntu-lightgrey" alt="Platforms">
  <img src="https://img.shields.io/badge/interface-text--based-green" alt="Text-based">
</p>

---

## 📖 About

**monopolylk** is a text-based implementation of the classic Monopoly board game, written in C. It simulates a full game: players take turns moving around the board, buying properties, paying rent, handling random events, and managing their finances until a winner emerges.

## ✨ Features

| | Feature |
|---|---|
| 🎮 | Turn-based gameplay for multiple players |
| 🗺️ | Board setup and property tracking |
| 💰 | Rent calculation loaded from an external `Rent.csv`, so values can be changed without recompiling |
| 🃏 | Event handling for chance-style squares and special tiles |
| 🏦 | Finance module for player balances, payments, and bankruptcy |
| 📝 | Game output logged to `output.txt` |

## 🗂️ Project Structure

```
monopolylk/
├── main.c       # Program entry point
├── game.c       # Core game loop and rules
├── board.c      # Board layout and squares
├── players.c    # Player state and actions
├── events.c     # Special events
├── finance.c    # Money handling
├── types.c      # Shared data structures
├── types.h      # Shared type definitions
├── Rent.csv     # Rent values
└── output.txt   # Game log
```

## 🚀 Getting Started

```bash
git clone https://github.com/htmweb/monopoly.git
cd monopoly
gcc *.c -o monopolylk
./monopolylk
```

> On Windows, run `monopolylk.exe` instead.

## 🖥️ Platforms

Tested on both **Windows** and **Ubuntu**.

## 👤 Author

Made by [htmweb](https://github.com/htmweb)

I have tested code in both windows and ubuntu environments.
You can also get the code from my GitHub repository.
https://github.com/htmweb/monopoly

