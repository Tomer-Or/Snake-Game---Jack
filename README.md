# Snake Game - Project 9

A Snake game written in **Jack** as part of the **Digital Systems / NAND2Tetris** coursework at **Reichman University**.

The player controls a snake, collects apples, grows in length, and tries to avoid colliding with the walls or with the snake's own body.

## Concept

This project implements the classic Snake arcade game in Jack. The game loop handles keyboard input, snake movement, apple placement, collision detection, score tracking, and the final game-over screen.

As the snake eats more food, it grows longer and the game becomes harder to control.

## Project Structure

The game is organized into small Jack classes, each with a clear responsibility:

- `Main.jack`  
  Entry point of the program. Creates a `Game` object, initializes it, runs the game loop, and disposes allocated memory.

- `Game.jack`  
  Coordinates the full game flow. It creates the snake, food, and scoreboard, reads keyboard input, updates movement, checks collisions, redraws the screen, and ends the game when needed.

- `Snake.jack`  
  Represents the snake itself. The snake's body is stored using coordinate arrays (`segmentX` and `segmentY`), and the class handles movement, turning, growth, wall collision, and self-collision.

- `Food.jack`  
  Represents the apple on the screen. It places food at pseudo-random positions and draws it directly into screen memory.

- `ScoreBoard.jack`  
  Tracks the player's score, displays it during gameplay, and shows the final score on the game-over screen.

- `Random.jack`  
  Supplies pseudo-random numbers used to place food on the screen.

## How It Works

1. The program starts in `Main.main()`.
2. `Game.new()` creates the main game objects.
3. `Game.init()` clears the screen, draws the snake, places the first apple, and shows the score.
4. `Game.runTime()` runs the main loop:
   - reads arrow-key input
   - turns and moves the snake
   - checks wall and self collisions
   - checks whether the snake has eaten the apple
   - updates the score and redraws the screen
5. When the snake crashes, the game-over screen is displayed.

## Controls

- Up arrow: move up
- Right arrow: move right
- Down arrow: move down
- Left arrow: move left

## Technical Notes

- The project uses **Jack OS** services such as `Screen`, `Keyboard`, `Output`, `Memory`, and `Sys`.
- The apple is drawn as a bitmap using direct memory writes.
- Food placement is pseudo-random rather than truly random.

## Motivation

We chose Snake because it is a simple but engaging game that maps well to the tools available in Jack. It was also a fun opportunity to practice arrays, modular design, basic game loops, and screen manipulation in a low-level environment.

## Demo Video

[Watch the project video](https://drive.google.com/file/d/19UEAphYAzu0-2Qsfj_15CGGhfsytGKsN/view?usp=sharing)

## Authors

- Ido Admoni - `ido.admoni@post.runi.ac.il`
- Tomer Oren - `tomer.oren@post.runi.ac.il`
