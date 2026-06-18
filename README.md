# Asteroids Game

## Description
This project is a classic arcade-style video game based on the original *Asteroids*. This project focuses on game loops, user input handling, and 2D rendering using the Pygame module. 

Players pilot a spaceship through an asteroid field, shooting down space rocks while carefully avoiding collisions to survive.

![Asteroids Gameplay](https://storage.googleapis.com/qvault-webapp-dynamic-assets/course_assets/YmSwzVB-691x478.gif)

---

## Prerequisites
Before setting up the project, ensure your system meets the following requirements:
* **Python 3.10+** (Python 3.13 is highly recommended due to Pygame compatibility limitations with 3.14)
* **The `uv` package manager**
* **Access to a Unix-like shell** (e.g., `bash`, `zsh`, or `fish`)

---

## Installation
This project uses `uv` to quickly manage virtual environments and dependencies. 

**1. Install `uv`**
If you don't already have `uv` installed, you can install it via the official standalone installer:
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```
*(Check the [official Astral documentation](https://github.com/astral-sh/uv) for other installation methods.)*

**2. Install Dependencies**
Navigate to the project directory and run the sync command. This will automatically read the `.python-version` file, create the virtual environment (`.venv`), and install all required dependencies from the `pyproject.toml` and `uv.lock` files:
```bash
uv sync
```

**3. Activate the Virtual Environment (Optional)**
If you are running the project using `uv run main.py`, `uv` will automatically use the virtual environment. However, if you want to activate it manually:
```bash
# For bash or zsh:
source .venv/bin/activate

# For fish:
source .venv/bin/activate.fish
```

---

## Usage
To launch the game, ensure your virtual environment is activated and run the main entry point via the CLI:

```bash
uv run main.py
```
