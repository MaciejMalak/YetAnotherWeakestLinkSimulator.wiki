# 🛠️ Project Architecture

This page provides a deep dive into the internal structure of **YAWLS**. The project follows a modular approach, separating concerns between game logic, configuration management, and the user interface.

---

## 🏗️ High-Level System Design

YAWLS is designed as a **state-driven local application** with an asynchronous-like broadcast to an external API (Discord). 

The flow of data can be visualized as follows:
1. **Inputs:** Local configuration files and real-time keyboard interrupts.
2. **Core:** State management (Chain, Bank, Timer, and session-based logic).
3. **Outputs:** Terminal UI (via `blessed`) and Discord Live HUD (via `requests`).

---

## 📂 Directory Structure & Module Responsibilities

```text
YetAnotherWeakestLinkSimulator/
├── logic/                      # Core business logic (Platform Independent)
│   ├── bank.py                 # Money/Points accumulation logic
│   ├── config.py               # Settings & Secure Key management
│   ├── discord_notifier.py     # Discord API Wrapper (Webhook)
│   ├── parser.py               # File parsing (txt to objects)
│   ├── question_status.py      # Enums for answer states
│   └── timer.py                # Game session time management
├── TUI/                        # Terminal User Interface layer
│   ├── questions_logic.py      # TUI-specific data handling
│   └── terminal.py             # Main UI loop, rendering, & input handling
├── main.py                     # Application Entry Point
├── participants.txt            # List of game participants (one per line)
├── properties.txt              # User-defined global settings
├── questions.txt               # Pool of questions and answers (Format: Q | A)
└── README.md                   # Project overview and documentation
```

---

## 🧩 Key Architectural Components

### 1. Secure Configuration Pattern (`config.py`)
To prevent sensitive data leaks, YAWLS implements a **Composite Configuration Pattern**. 
* The system reads a public `properties.txt` for base settings.
* It dynamically searches for a `.gitignore`-protected `discord_key.txt`. 
* If found, it performs an in-memory string injection (`YOUR_KEY` replacement), ensuring that secrets never exist in the codebase or version control history.

### 2. State Decoupling (`logic` vs `TUI`)
The game's "brain" (logic) is strictly separated from its "eyes" (UI). 
* The `GameTimer` and `Bank` classes are agnostic of the display method.
* This architecture supports "Plug-and-Play" UI modules, allowing the core game to run regardless of the output medium.

### 3. The Broadcast Pattern (`DiscordNotifier`)
Instead of a continuous bot connection, YAWLS uses a **Fire-and-Forget Broadcast** via Webhooks.
* **POST:** Initializes the HUD and sends end-of-session notifications.
* **PATCH:** Updates the existing Discord message ID. This reduces network overhead and ensures a clean, non-spammy user experience.

---

## ⏱️ Technical Challenges & Solutions

### Syncing Local vs. Remote Timers
**Problem:** Network latency makes it impossible to sync a local countdown with a remote one second-by-second.
**Solution:** YAWLS uses **Native Discord Relative Timers** (`<t:UNIX:R>`). By broadcasting the calculated end-time timestamp, Discord handles the countdown locally on participants' devices, ensuring 100% accuracy regardless of lag.

---

## 🛣️ Future Roadmap

### 🎨 UI/UX Refinement
The primary focus for upcoming versions is a complete overhaul of the Host Panel's aesthetics. This includes:
* Enhanced color feedback for correct/incorrect answers.
* More intuitive layout transitions.
* Improved visual indicators for the current money chain level.

### 📊 Persistent Statistics
Developing a system to track player performance across sessions.
* **Metric Tracking:** Accuracy rates, banking efficiency, and chain contribution per player.
* **Persistent Storage:** Implementing a reliable data storage solution to save session results (to be decided, focusing on lightweight and human-readable formats).
* **End-of-Game Summaries:** Generating a "Weakest Link" report based on gathered statistics.