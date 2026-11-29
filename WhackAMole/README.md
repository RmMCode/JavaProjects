# Whac-A-Mole Game in Java
A custom Whac-A-Mole-style desktop game built in Java using Swing and AWT. The project applies object-oriented programming, event-driven programming, timers, and GUI development to create an interactive reaction-based game.

## Features
- 3×3 interactive game board
- Random mole spawning
- Multiple hazard tiles using Piranha Plant graphics
- Score tracking
- High-score tracking
- Game-over detection
- Reset button to restart the game
- Timed object spawning using Swing `Timer`
- Image-based game elements
- Click-based event handling

## Gameplay
The goal is to click the mole whenever it appears on the board while avoiding the Piranha Plants.
- Clicking the mole adds points to the score.
- Clicking a Piranha Plant ends the game.
- The mole and Piranha Plants appear at randomly selected positions.
- The game tracks the player's current score and high score.
- The reset button starts a new game while preserving the high score.

## Technologies and Concepts
- Java
- Java Swing
- Java AWT
- Object-Oriented Programming
- Event-driven programming
- Action listeners
- Swing timers
- Randomized game behavior
- Collections such as `ArrayList` and `HashSet`
- GUI design and image rendering

## Project Structure
- `App.java` — launches the Whac-A-Mole application
- `WhacAMole.java` — contains the GUI, game logic, scoring, timers, event handling, and reset functionality
- Image assets — graphics used for the mole and Piranha Plant game elements

## How It Works
The application uses a 3×3 grid of buttons as the game board. Swing timers periodically place the mole and Piranha Plants on randomly selected tiles.

The mole timer moves the mole approximately once per second, while the plant timer places multiple hazard tiles at regular intervals. Button click listeners determine whether the player clicked the mole or a hazard and update the game state accordingly.

## What I Learned
This project helped me strengthen my understanding of Java GUI development and event-driven programming. I gained experience working with Swing components, timers, event listeners, randomization, collections, state management, scoring systems, and interactive game logic.
