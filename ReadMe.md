# Pac-Man Game

A Python-based Pac-Man game implementation using Pygame. This project recreates the classic arcade game with Pac-Man navigating a maze, collecting pellets while avoiding ghosts.

## Features

- **Player Control**: Guide Pac-Man through the maze using arrow keys
- **Ghost AI**: Ghosts with intelligent pathfinding using scatter and chase modes
- **Power Pellets**: Eat power pellets to turn ghosts blue (freight mode) for temporary invincibility
- **Node-Based Navigation**: Uses a graph-based node system for smooth pathfinding and collision detection
- **Maze System**: Maze layouts loaded from text files with customizable configurations

## Game Components

- `pacman.py` - Pac-Man character with player input handling
- `ghost.py` - Ghost entities with AI behavior (Blinky, Pinky, etc.)
- `nodes.py` - Node graph system for maze navigation and pathfinding
- `pellets.py` - Pellet and power pellet management
- `modes.py` - Game mode controller (scatter, chase, freight, spawn modes)
- `entity.py` - Base class for all game entities

## Running the Game

Execute the main game loop:
```bash
python run.py
```

## Dependencies

- Python 3.x
- Pygame
- NumPy
