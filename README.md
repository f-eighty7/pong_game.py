# Ping Pong

Classic Pong game built with Python's Turtle module.

![Ping Pong Game](image.png)

## Controls

| Player | Move Up | Move Down |
|--------|---------|-----------|
| Left   | `W`     | `S`       |
| Right  | `↑`     | `↓`       |

## Features

- Two-player local multiplayer
- Ball speeds up with each paddle hit
- Score tracking for both players

## How to Run

```bash
python main.py
```

> Requires Python 3 — no external dependencies.

## Project Structure

```
ping_pong/
├── main.py         # Game loop and setup
├── ball.py         # Ball movement and collision logic
├── paddle.py       # Paddle behaviour
└── scoreboard.py   # Score display
```
