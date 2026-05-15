# 📺 Welcome to YAWSS (Yet Another Weakest Link Simulator)

Welcome to the official documentation for **YAWSS**! This project is a terminal-based simulator of the popular game show "The Weakest Link," written entirely in Python. It is designed to give the Host full control over custom game sessions (e.g., played with friends over voice communicators like Discord).

## ✨ Key Features

* **Terminal User Interface (TUI):** A fully interactive, retro-style host panel powered by the `blessed` library.
* **Dynamic Parsing:** Automatically loads custom questions and participant lists from simple text files.
* **Game State Management:** Built-in core logic for handling correct/incorrect answer chains, banking money, and rotating players turn-by-turn.
* ⏳ *Upcoming: Asynchronous countdown timer.*
* ⏳ *Upcoming: Discord bot integration for sending questions directly to participants.*

---

## 🚀 Quick Start

### Prerequisites
* Python 3.10 or newer
* `blessed` library

### Installation

1. Clone the repository to your local machine:
   `git clone https://github.com/YOUR_USERNAME/YAWSS.git`

2. Navigate to the project directory and install the required dependencies:
   `pip install blessed`

3. Launch the game (always execute from the main file to ensure correct path resolution):
   `python main.py`

---

## ⚙️ Configuration (Game Files)

Before running a session, make sure to set up your game files located in the root directory:

* **`questions.txt`**: Your database of questions and answers. 
* **`participants.txt`**: The roster of players. Enter one name or nickname per line. The game will automatically iterate through this list and loop back to the beginning when the round ends.

---

## 🎮 Host Controls

The Host manages the entire game flow using quick keyboard shortcuts. The interface reacts instantly without interrupting the game loop:

| Key | Action | Description |
| :--- | :--- | :--- |
| `[Space]` | **Correct Answer** | Increases the chain, moves to the next player, and loads a new question. |
| `[Backspace]` | **Incorrect Answer** | Breaks the chain (resets to 0), moves to the next player, and loads a new question. |
| `[Enter]` | **BANK** | Secures the current chain amount into the main Bank. |
| `[Q]` | **Quit** | Safely exits the TUI and closes the application. |

---
*Developed as an educational and entertainment project.*