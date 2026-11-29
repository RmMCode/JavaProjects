# Pac-Man Game in Java
A custom desktop game that is inspired by Pac-Mna built in Java using Swing and AWT. The project applies object-oriented programming, event-driven programming, collision detection, and game-loop concepts to create an interactive tile-based game.

## Features
- Player-controlled Pac-Man movement using the arrow keys
- Tile-based maze with wall collision detection
- Multiple ghosts with randomized movement behavior
- Portal teleportation across the sides of the maze
- Food collection and score tracking
- Power pellets with temporary ghost-state changes
- Collectible cherry worth bonus points
- Three-life system and game-over handling
- High-score tracking
- Pause and resume functionality
- Manual game reset
- Level-completion detection and automatic level reset
- Direction-specific Pac-Man graphics

## Controls
- **Arrow Keys** — Move Pac-Man
- **P** — Pause or resume the game
- **R** — Reset the game

## Technologies and Concepts
- Java
- Java Swing
- Java AWT
- Object-Oriented Programming
- Inheritance
- Event handling
- Game loops
- Collision detection
- `HashSet` collections
- Keyboard input
- 2D graphics and image rendering

## Project Structure
- `App.java` — creates the game window and launches the Pac-Man game
- `PacMan.java` — contains the game logic, map, movement, collision detection, scoring, rendering, and controls
- Image assets — sprites for Pac-Man, ghosts, walls, power pellets, and cherries

## How It Works
The game uses a character-based tile map to define the maze layout and locations of walls, Pac-Man, ghosts, food, power pellets, and the cherry. Game objects are represented using a reusable `Block` class containing position, dimensions, movement direction, velocity, and image data.

A Swing `Timer` drives the game loop, while keyboard events control Pac-Man's movement and game actions. Collision checks handle walls, ghosts, food, power pellets, and collectible items.

## What I Learned / Key Takeaways
This project strengthened my understanding of object-oriented programming and interactive application development in Java. I gained experience using inheritance, event listeners, timers, collections, collision detection, keyboard controls, and 2D rendering while combining these components into a complete playable game.
