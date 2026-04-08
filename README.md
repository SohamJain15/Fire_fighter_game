# Fire Fighter Maze Game

A 2D arcade-style maze game built with `pygame`, where you drive a fire engine through a randomly generated city maze to extinguish fires before time runs out.

## Features

- Procedurally generated maze every level
- Randomized fire location (goal) and time power-up spawn
- Countdown timer with increasing difficulty across levels
- 3-life system
- Background music and sound effects for events

## Gameplay

- You start each level at the top-left road tile.
- Reach the fire icon to clear the level.
- If time reaches `0`, you lose a life and retry.
- You have `3` lives total.
- Collect the alarm clock power-up to gain extra time.

## Controls

- `Arrow Keys`: Move fire engine (`Up`, `Down`, `Left`, `Right`)
- `Close Window`: Quit game

## Requirements

- Python 3.9+
- `pygame`

## Setup

1. Open a terminal in the project folder.
2. Install dependencies:

```bash
pip install pygame
```

## Run

```bash
python main.py
```

## Project Files

- `main.py`: Main game loop, maze generation, rendering, level/life logic
- `fire_engine.png`: Player sprite
- `fire.png`: Fire/goal sprite
- `alarm_clock.png`: Time boost power-up sprite
- `building*.png`, `road2.png`: Maze/environment tiles
- `*.mp3`, `*.wav`: Music and sound effects

## Troubleshooting

- If audio files fail to load, check file names/extensions in `main.py` against actual files in the folder.
- Ensure all asset files remain in the same directory as `main.py`.

