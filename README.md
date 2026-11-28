# Pokémon RPG Battle: Python & Pygame

A small, Pokémon-inspired **turn-based battle prototype** I built with Python and Pygame.

I've loved Pokémon for years, and I wanted to understand what it takes to build a battle system myself, from choosing a Pokémon to calculating damage and handling turns. This started as a school project and became my first game project beyond Scratch. It was a fun way to turn something I love into a programming challenge!

## Features

- **Choose your Pokémon:** Play as Charmander, Bulbasaur, or Squirtle.
- **Turn-based combat:** Use Tackle or your Pokémon's special move; your opponent chooses a move automatically.
- **Type effectiveness:** Fire, Water, and Grass attacks have different effects depending on the defending Pokémon's type.
- **HP and battle outcomes:** Damage affects each Pokémon's HP, and a battle ends when one faints.
- **Animated sprites:** Pokémon animations appear on the selection and battle screens.
- **Player input:** Enter trainer names, select Pokémon, and choose attacks with the keyboard.

> **Note:** This is a battle prototype, not a complete RPG or a two-player multiplayer game. You select both Pokémon before the battle, and the second Pokémon is controlled by the computer.

## Built With

- **Python:** game logic and object-oriented programming
- **Pygame:** graphics, keyboard/mouse input, and the game loop

## Getting Started

### 1. Download the project

Clone the repository:

```bash
git clone https://github.com/bajrose19/Pokemon-RPG-Battle-Python-Prototype.git
cd Pokemon-RPG-Battle-Python-Prototype
```

Or download the repository ZIP from GitHub and extract it.

### 2. Install Pygame

Make sure Python is installed, then run:

```bash
python -m pip install pygame
```

### 3. Extract the game assets

Extract the included `assets.zip` file. Make sure the resulting **`assets` folder is in the same directory as `main.py`**.

The expected structure looks like this:

```text
Pokemon-RPG-Battle-Python-Prototype/
├── main.py
└── assets/
    ├── pokeball.jpeg
    ├── battle_bg.jpg
    ├── lobby_img.png
    └── pokemon sprites/
        ├── charmander_frames/
        ├── charmander_backframes/
        ├── bulbasaur_frames/
        ├── bulbasaur_backframes/
        ├── squirtle_frames/
        └── squirtle_backframes/
```

### 4. Start the game

```bash
python main.py
```

On systems where the Python command is `python3`, use `python3` instead.

## Controls

| Screen | Action | Control |
| --- | --- | --- |
| Trainer name | Click the input box and type | Mouse + keyboard |
| Trainer name | Confirm name | Enter |
| Pokémon selection | Move through Pokémon | ↑ / ↓ |
| Pokémon selection | Select Pokémon | Enter |
| Battle | Use Tackle | `1` |
| Battle | Use special move | `2` |

## How the Battle System Works

The game uses a shared `Pokemon` class with separate `Charmander`, `Bulbasaur`, and `Squirtle` subclasses. Each Pokémon has stats, HP, attacks, and sprite animations.

Normal attacks account for defense; special attacks also account for special defense and type effectiveness. For example:

- **Fire** is strong against Grass.
- **Water** is strong against Fire.
- **Grass** is strong against Water.

After the player's move, the computer selects either a normal or special attack at random. The battle continues until a Pokémon faints.

## What I Learned

Building this project helped me practice:

- Using **classes and inheritance** to share behavior across different Pokémon.
- Translating game rules into **damage calculations and turn logic**.
- Handling **keyboard events, game state, and animation frames**.
- Debugging how different pieces of an interactive program work together.

One of the most interesting challenges was making the battle logic respond correctly to player choices while keeping the on-screen information up to date.

## Ideas for Future Improvements

- Separate battle logic from graphics and input handling.
- Add automated tests for damage calculations and turn outcomes.
- Add more Pokémon, attacks, and battle options.
- Improve visual feedback and refine the HP display.

---

Thanks for checking out my project! I'm still learning game development and would love constructive feedback. 💜
