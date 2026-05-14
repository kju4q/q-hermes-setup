# Setting up Hermes Agent — what I'd tell a friend

These are the notes I wish I had when I set up Hermes Agent on my Mac. The official docs are good, but they don't catch the small things that trip people up on the first install. This is the path from zero to a working agent in your Telegram, with the gotchas I hit named where they matter.

I used Anthropic (Claude Sonnet 4.6) as the model and Telegram as the platform. You can swap either later. The setup below assumes those choices.

---

## What you need before you start

A Mac, Linux, or WSL2 on Windows. An Anthropic API key with API credit (not just a Claude.ai subscription, see Section 7). A Telegram account. About one to two hours of focused time. Have your terminal and a text editor ready.

---

## 1. Install Hermes

One curl command from the Hermes GitHub:

    curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash

This pulls down everything, sets up the Python virtual environment, installs dependencies, and registers the `hermes` command. Takes anywhere from a few minutes to fifteen depending on what your machine already has installed.

If after install you run `hermes` and get `command not found`, your shell doesn't have `~/.local/bin` on its PATH yet. Run this to fix it for the current session:

    export PATH="$HOME/.local/bin:$PATH"

And run this to make it permanent:

    echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
    source ~/.zshrc

(Use `.bashrc` instead if you're on bash.)

---

## 2. Run the setup wizard

    hermes setup

The wizard walks you through provider, model, terminal backend, and messaging. My picks:

- **Provider:** Anthropic (you can pick OpenRouter, Nous Portal, or others, but Anthropic is the most direct path if you already have a Claude account).
- **Authentication:** If you have Claude Code installed, the wizard will auto-detect those credentials. Use them. You'll still need to add an explicit `ANTHROPIC_API_KEY` to the .env file later (see Section 5).
- **Model:** Claude Sonnet 4.6. It's the cost/quality sweet spot for agent tasks. Opus is overkill unless you need deep reasoning.
- **Terminal backend:** Local. You can move to Docker or a cloud VM later.
- **Working directory:** `~` (your home directory).
- **Sudo support:** No. The agent shouldn't run admin commands without you in the loop.
- **Messaging platform:** Telegram.

The wizard sometimes exits to a "launch chat now?" prompt that fails with a Python error when it tries to hand off control. Not a real problem. Just close the terminal, open a fresh one, and continue.

---

## 3. Create your Telegram bot

In Telegram, open a chat with `@BotFather`. It's the official Telegram-built bot for managing bots, verified blue checkmark.

Send `/newbot`. BotFather will ask for:

- A display name (anything, e.g. "Friday")
- A username (must end in `bot`, e.g. `myfirstagent_bot`)

When you finish, BotFather gives you a bot token. It looks like `1234567890:ABCdefGHIjkl...`. **Save this immediately.** You won't see it cleanly again.

Then tap the `t.me/yourbot_username` link BotFather sends, open the chat with your new bot, and send it any message (`/start` works). This is required, Telegram blocks bots from messaging strangers, so you have to message it first to opt in.

While you're at it, set the About and Description for your bot via `/mybots` → your bot → Edit Bot. Makes the bot feel real when people view its profile.

---

## 4. Get your Telegram chat ID

Your chat ID is the numeric ID Telegram assigns to your personal account. Hermes needs it to know who to send messages to.

In your browser, open:

    https://api.telegram.org/bot<YOUR_TOKEN>/getUpdates

Replace `<YOUR_TOKEN>` with your actual bot token (no space between `bot` and the token, it's one word).

You'll see a JSON response. Look for `"chat":{"id":987654321,...}`. The number after `"id":` is your chat ID, usually nine to ten digits.

Note: don't confuse `update_id` with `chat.id`. They're different fields. You want `chat.id`.

If the response is empty (`{"ok":true,"result":[]}`), send a fresh message to your bot in Telegram and refresh the page. Telegram only shows recent updates.

This URL contains your bot token. Close the tab when you're done, and don't include it in any screen recording.

---

## 5. Wire it up in the .env file

Open the env file:

    open -a TextEdit ~/.hermes/.env

If you use TextEdit, check the Format menu and make sure it's set to plain text, not rich text.

**The big gotcha here:** many of the Telegram variables in this file are commented out by default. They start with `#`, which means they're treated as notes, not settings. You have to uncomment them by removing the `#`.

Set these four lines:

    TELEGRAM_BOT_TOKEN=<your bot token from BotFather>
    TELEGRAM_ALLOWED_USERS=<your chat ID from Section 4>
    TELEGRAM_HOME_CHANNEL=<your chat ID>
    ANTHROPIC_API_KEY=<your Anthropic API key>

The home channel tells Hermes where to send scheduled outputs (cron jobs, etc.). The allowed users list is who can talk to the bot. For personal use, both are your chat ID.

About `ANTHROPIC_API_KEY`: even if the setup wizard auto-detected Claude Code credentials, the gateway is a separate background process and needs the key explicit in .env. Add it.

Save the file. Plain text. Close the editor.

---

## 6. Anthropic billing, the gotcha that cost me an hour

If you have a paid Claude.ai subscription (Pro or Team), the balance you see in your account is for the Claude.ai app. **That balance can't be spent by third-party apps via the API.** Hermes will error out with something like "Third-party apps now draw from your extra usage."

Fix: go to `claude.ai/settings/usage`, turn on Extra usage, and add credit. Ten dollars (or euros) is plenty to cover heavy setup testing and weeks of agent use on Sonnet.

You can also set a monthly spend cap on the same page. I recommend setting one so a runaway loop can't drain your account.

---

## 7. Start the gateway

    hermes gateway start

On Mac, this creates a launchd service that runs in the background. The bot keeps running even after you close the terminal. You don't need to keep a window open.

Verify it's alive:

    hermes gateway status

You should see PID, paths to log files, and a service definition.

Now message your bot in Telegram. Wait up to thirty seconds for the first reply. After that it's fast.

---

## 8. Quick fixes if something doesn't work

**"hermes: command not found"** → PATH issue, see Section 1.

**Bot doesn't reply** → Check the gateway log:

    tail -50 ~/.hermes/logs/gateway.log

The error is usually obvious once you see it.

**"Provider authentication failed"** → Either `ANTHROPIC_API_KEY` is missing from .env (Section 5) or the billing issue from Section 6.

**"No messaging platforms enabled"** in the log → Your Telegram variables in .env are commented out. Uncomment them (Section 5).

**Bot replies but with the wrong personality or in an unexpected style** → Run `hermes model` to verify the model is what you set in the wizard.

**Bot's response is fine but you want it different** → Just tell it. The agent listens and adjusts. If you want the adjustment to stick, ask it to save the pattern as a skill (see Section 9).

---

## 9. Your first real task

Once the bot is replying, you have a working agent. Now give it something real to do.

Here's the prompt I used to get my Friday GitHub recap. You can also grab it as a standalone file at [`prompts/friday-github-recap.md`](prompts/friday-github-recap.md):

> Read my GitHub commits from user [your username] for the past 7 days. Then write me a Friday recap message. Rules: open with one casual sentence summarizing the week. Group commits by repo. For each repo, write 1-2 sentences interpreting what happened, not just listing commit messages. Use lowercase casual tone. Write dates as days of the week (Tuesday, yesterday), never ISO timestamps. No bullet points, no markdown headers, no emojis except maybe one at the very end. End with one observation about the week. Total length: 5-8 sentences maximum. Sound like a thoughtful friend, not a corporate Slack bot.

Send that. The first response will be the proof your agent works.

Once you like the output, ask Hermes to save the pattern as a reusable skill. Tell it the trigger phrases you want (like "friday recap" or "weekly github") and ask it to document the endpoint, the fallback logic, and the voice rules. It'll write the skill to `~/.hermes/skills/` and auto-load it whenever the trigger phrases come up.

The actual SKILL.md file Hermes wrote on my computer is in [`skills/friday-github-recap/SKILL.md`](skills/friday-github-recap/SKILL.md) once Phase 1 is locked, so you can see what a self-written skill file looks like.

---

## 10. Where to go from here

Once your first task is running, you can:

- Schedule tasks to run automatically on a cron (Hermes has built-in cron support, see the docs).
- Add more platforms (Discord, Slack, Signal, WhatsApp, Email).
- Browse the Hermes Skills Hub (`agentskills.io`) for community-built skills.
- Spawn subagents for parallel workstreams.

Hermes docs: `hermes-agent.nousresearch.com/docs`

Hermes Discord: linked from the GitHub README.

---

That's the full setup. The bot replies, the skills auto-load, the agent runs in the background. From here it's all about what you give it to do.
