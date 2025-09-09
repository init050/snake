# Classic Snake Game

This project is a classic implementation of the Snake game, built with Python and the `tkinter` library.

## Project Overview

The Classic Snake Game is a fun and interactive desktop game where the player controls a snake, guiding it to eat food and grow longer. The game ends if the snake runs into the wall or its own body.

This project is a great example of game development in Python and showcases how to use the `tkinter` library for creating simple graphical applications.

## Features

*   **Classic Snake gameplay:** Control a snake to eat food and grow longer.
*   **Score tracking:** The game keeps track of your score as you eat food.
*   **Game over detection:** The game ends when the snake collides with the walls or itself.
*   **Simple controls:** Use the arrow keys to control the direction of the snake.
*   **Restart button:** A restart button is available (though the functionality is not yet implemented).

## Technologies Used

*   **Language:** Python
*   **GUI Library:** [tkinter](https://docs.python.org/3/library/tkinter.html)

## Installation and Setup

To play this game, you'll need to have Python installed on your system. The `tkinter` library is included with most standard Python installations.

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/init050/snake.git
    cd snake
    ```

## How to Play

1.  **Run the game:**
    ```bash
    python snake.py
    ```

2.  **Use the arrow keys:**
    *   Use the **Up**, **Down**, **Left**, and **Right** arrow keys to control the direction of the snake.

3.  **Eat the food:**
    *   Guide the snake to the orange food pellets to score points and make the snake grow longer.

4.  **Avoid collisions:**
    *   The game is over if you run into the edge of the screen or into the snake's own body.

## Future Improvements

*   **Implement the restart functionality:** The "Restart" button is currently in the UI but doesn't do anything. This could be implemented to allow the player to start a new game.
*   **Increasing difficulty:** The game could be made more challenging by increasing the speed of the snake as the score increases.
*   **High score tracking:** Add a feature to save and display the high score.
*   **Sound effects:** Add sound effects for eating food and for the game over event.
*   **Pause functionality:** Allow the player to pause and resume the game.
