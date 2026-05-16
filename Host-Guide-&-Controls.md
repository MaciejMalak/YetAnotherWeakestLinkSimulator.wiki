# 🎮 Host Guide & Controls

Welcome to the control center of **YAWLS**! The Host Panel is a terminal-based interface designed to be fast, responsive, and easy to read during a live game. 

This guide will show you how to set up your game files and operate the terminal controls smoothly.

---

## 📝 Pre-Game Setup (Files)

Before you run `python main.py`, you need to populate the game with your content. The simulator reads data directly from two text files located in the root directory.

### 1. `participants.txt`
Add the names of your players here. 
* Write **one name per line**.
* Example:
  ```text
  Alice
  Bob
  Charlie
  ```

### 2. `questions.txt`
Add your pool of questions and answers here. 
* Every line that doesn't start with a hashtag (`#`) is treated as a question.
* **Format:** `Question | Answer` (the pipe symbol `|` is used as a separator).
* Example:
  ```text
  What is the capital of France? | Paris
  In computing, what does RAM stand for? | Random Access Memory
  What is 2+2? | 4
  ```

---

## 🖥️ The Host Interface

Once you start the game, the terminal will clear and display the **Host Panel**. Here is what you will see on your screen:

* **Question:** The current question you need to read out loud to the participant.
* **Answer:** The correct answer for your reference.
* **Chain:** The current streak of consecutive correct answers.
* **Bank:** The total amount of money safely secured in this round.
* **Time Remaining:** A live countdown timer for the round.
* **Current Participant:** The name of the player who must answer the current question.

*Note: As you interact with the panel, the Discord HUD will automatically update in real-time to reflect the current Question, Participant, Chain, and Bank.*

---

## ⌨️ Keyboard Controls

The game is controlled entirely via keyboard shortcuts to ensure you can react instantly without needing a mouse.

| Key | Action | Description |
| :--- | :--- | :--- |
| `[Space]` | **Correct Answer** | Registers a correct answer, increases the current Chain, and immediately loads the next question/participant. |
| `[Backspace]` | **Incorrect Answer** | Registers an incorrect answer, **breaks the Chain (resets to 0)**, and loads the next question/participant. |
| `[Enter]` | **Bank** | Secures the money from the current Chain into the Bank, resets the Chain to 0, and updates the Discord HUD instantly. *(Participants must shout "Bank!" before you read the next question).* |
| `[Q]` | **Quit / End Round** | Safely terminates the game. It freezes the Discord HUD timer (marking it as "Stopped") and sends a disconnection message to the server. |

---

## 💡 Pro-Tips for the Host
* **Keep your hands on the keyboard:** The layout is designed so you can keep one finger on `Space`, one on `Backspace`, and one near `Enter` for rapid banking.
* **Watch the Discord limits:** The Discord Webhook updates instantly, but if you spam keys *too* fast (e.g., holding down Space), Discord might temporarily delay the update due to API rate limits. Normal gameplay speed is fully supported!