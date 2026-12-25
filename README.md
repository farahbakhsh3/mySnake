# mySnake

A desktop Snake game built with Python and Pygame. Guide the snake, collect fruit to increase your score and speed, and avoid colliding with yourself or obstacles.

## Features

- Three difficulty levels: Easy, Medium, and Hard.
- Score increases when the snake collects fruit.
- Game speed increases as the score grows, up to the selected difficulty's speed limit.
- Medium difficulty adds stationary wall obstacles.
- Hard difficulty adds moving wall obstacles.
- The snake wraps around the edges of the playfield.
- Restart the game after a collision without relaunching the program.

## Requirements

- Python 3
- Pygame

## Installation

1. Clone this repository:

   ```bash
   git clone https://github.com/farahbakhsh3/mySnake.git
   cd mySnake
   ```

2. (Optional) Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   ```

   On Windows:

   ```powershell
   .venv\Scripts\Activate.ps1
   ```

   On macOS or Linux:

   ```bash
   source .venv/bin/activate
   ```

3. Install Pygame:

   ```bash
   python -m pip install pygame
   ```

## Run

From the repository directory, execute:

```bash
python main.py
```

The game opens a Pygame window and asks you to select a difficulty.

## Controls

| Input | Action |
| --- | --- |
| `E` | Easy difficulty |
| `M` | Medium difficulty |
| `H` | Hard difficulty |
| Arrow keys | Change the snake's direction |
| `Y` | Play again after game over |
| `N` | Quit after game over |
| Close window | Quit the game |

The snake cannot immediately reverse into the opposite direction.

## Project structure

```text
mySnake/
├── main.py    # Game loop, input handling, movement, collisions, and rendering
├── README.md  # Project documentation
├── CHANGELOG.md
└── LICENSE    # GNU General Public License v3
```

The game logic is contained in the `SnakeGame` class in `main.py`. Pygame provides the window, event handling, drawing, and frame timing.

## Development and tests

There is currently no automated test suite or separate lint configuration in this repository. The application can be smoke-tested by installing Pygame and running `python main.py`, then checking all three difficulty selections, movement, fruit collection, obstacle collisions, and the replay flow.

## License

This project is distributed under the GNU General Public License v3. See [LICENSE](LICENSE) for the full text.
