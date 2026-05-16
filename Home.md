# 🔗 Yet Another Weakest Link Simulator (YAWLS)

![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat-square&logo=python)
![Terminal](https://img.shields.io/badge/Interface-TUI-lightgrey?style=flat-square)
![Discord](https://img.shields.io/badge/Integration-Discord_Webhooks-5865F2?style=flat-square&logo=discord)

Welcome to **Yet Another Weakest Link Simulator (YAWLS)**! This project is a feature-rich, terminal-based (TUI) simulator inspired by the classic TV game show. It provides a comprehensive Host Panel for managing the game locally, while simultaneously broadcasting a live, dynamic HUD (Heads-Up Display) directly to a Discord server for the participants.

## ✨ Key Features

* **Interactive Host Panel (TUI):** Built with the `blessed` library, providing a clean, responsive terminal interface for the game host to read questions, manage the bank, and track the chain.
* **Real-Time Discord HUD:** Seamlessly integrates with Discord via Webhooks. It pushes live game updates (current question, active participant, money banked) to a dedicated channel.
* **Dynamic Message Updating:** Utilizes `PATCH` requests to update a single Discord message in real-time, preventing channel spam and ensuring a clean user experience.
* **Native Timers:** Implements native Discord UNIX timestamps for localized, automatic countdowns that don't overload the host's network.
* **Secure Configuration:** Employs environment-style key management to keep your private Discord webhooks secure and out of version control.

## 🚀 Quick Start

Follow these steps to get the simulator running on your local machine.

### 1. Prerequisites
Ensure you have Python 3 installed. Clone this repository and install the required dependencies:
```bash
git clone [https://github.com/YOUR_USERNAME/YetAnotherWeakestLinkSimulator.git](https://github.com/YOUR_USERNAME/YetAnotherWeakestLinkSimulator.git)
cd YetAnotherWeakestLinkSimulator
pip install -r requirements.txt
```

### 2. Configuration
Before starting the game, you need to set up the questions, participants, and the Discord integration.
1. Add your questions to `questions.txt`.
2. Add your players to `participants.txt`.
3. Set up your Discord Webhook (See the [Discord Setup Guide](wiki-link-here) for detailed instructions).
4. **Important:** Create a `discord_key.txt` file in the root directory and paste your private webhook key inside to keep it safe from version control.

### 3. Run the Simulator
Once configured, launch the Host Panel by running:
```bash
python main.py
```

## 📖 Documentation & Wiki

To get the most out of YAWLS, please refer to our Wiki pages:
* [⚙️ Discord Webhook Setup](wiki-link-here) - Learn how to safely connect the game to your server.
* [🎮 Host Guide & Controls](wiki-link-here) - Master the terminal controls (Space, Backspace, Enter, Q) and game flow.
* [🛠️ Project Architecture](wiki-link-here) - A deep dive into the code structure and logic behind the simulator.