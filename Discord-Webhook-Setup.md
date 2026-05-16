# ⚙️ Discord Webhook Setup

This guide will walk you through connecting your local **YAWLS** Host Panel to your Discord server. By using a Webhook, the simulator can send and update a live Heads-Up Display (HUD) directly in a text channel, allowing participants to see the current question, banked money, and a live countdown timer.

---

## Part 1: Creating the Webhook in Discord

You don't need to create a complex Discord Developer Application or invite a bot. Webhooks are built right into Discord channels!

1. Open your Discord server.
2. Hover over the text channel where you want the game updates to appear, click the **Gear icon (Edit Channel)**.
3. Navigate to the **Integrations** tab on the left menu.
4. Click on **Webhooks** and then **New Webhook**.
5. Customize your Webhook:
   * **Name:** Give it a cool name (e.g., "The Weakest Link Host").
   * **Avatar:** Upload a custom avatar if you'd like.
6. Click the **Copy Webhook URL** button. 

> ⚠️ **SECURITY WARNING:** Treat this URL like a password. Anyone with this URL can send messages to your channel. **Never commit the full URL to GitHub!**

---

## Part 2: Secure Local Configuration

A standard Discord Webhook URL looks like this:
`https://discord.com/api/webhooks/1234567890123456789/aBcDeFgHiJkLmNoPqRsTuVwXyZ...`

To keep your server safe, YAWLS uses a two-file system. We keep the base URL public and store the secret token locally.

### Step 1: The Public Config (`properties.txt`)
Open the `properties.txt` file in the root directory of your project. Make sure the Webhook setting looks exactly like this:

```text
# Your discord key, if you don't want to use one leave the next line as it is
discord_webhook_url = [https://discord.com/api/webhooks/YOUR_KEY](https://discord.com/api/webhooks/YOUR_KEY)
```
*(Leave the word `YOUR_KEY` exactly as it is. Do not paste your actual key here!)*

### Step 2: The Secret Key (`discord_key.txt`)
1. Create a new text file in the root directory (next to `main.py`) and name it exactly **`discord_key.txt`**.
2. Paste **ONLY the secret part** of your Webhook URL into this file. This is the entire string of numbers and letters *after* `https://discord.com/api/webhooks/`.
3. Save the file.

*Note: The `.gitignore` file is already configured to ignore `discord_key.txt`, ensuring your secret key will never be accidentally uploaded to version control.*

---

## Part 3: Testing the Integration

You are all set! To test if everything is working:

1. Run the simulator: `python main.py`
2. Once the Host Panel loads, press `Space` or `Backspace` to initiate a question.
3. Check your Discord channel. You should see a live embed with the current question, active participant, and a ticking timer!

### Troubleshooting
* **Nothing is sending to Discord?** Double-check that `discord_key.txt` contains no extra spaces or empty lines.
* **ModuleNotFoundError?** Make sure you run `python main.py` from the root directory of the project, not from inside the `/logic` or `/TUI` folders.