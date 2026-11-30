---
url: /mod/claw/cookbook-2.md
---

# Connect AI Agent to Feishu

When integrating AI with Feishu, many developers face a common problem: existing solutions (like openclaw) often require binding to their built-in Agent engine to process messages. But if your workflow heavily depends on local engines like Claude Code, Cursor, or Codex, this forced binding becomes a limitation.

The `x claw` + `x feishu` toolchain provided by **`x-cmd`** solves this problem: you decide how to receive Feishu messages and which AI engine (Claude / Codex / Kimi / Gemini) processes them — **you have full control**.

## Connect to Feishu Private Chat

The following steps integrate the AI Agent with Feishu private chat, turning the Agent into your personal AI assistant — chat with it directly in Feishu, and have it help you anytime.

### Step 1: Login to Feishu and Configure Bot

Run the following command and scan the QR code to login to Feishu:

```bash
x feishu login
```

<img src="/image/mod/claw.2_1.webp" alt="feishu login" style="max-width: 400px; width: 100%;" />

After scanning the QR code with the Feishu App, you'll be prompted to choose:

- **Select Existing Bot**: If you've created a Feishu bot before, you can select it directly
- **Create New Bot**: Choose this for first-time use, and the system will automatically create a Feishu bot

After successful login, the bot credentials (app_id and app_secret) are automatically saved, and the bot sends you a message to get the private chat id (required to start the private chat monitoring service).

### Step 2: Configure AI Agent

Run the interactive configuration command and select the Agent tool you want to use:

```bash
x agent init
```

- **Existing Configuration**: If you've previously configured Claude Code or Codex, you can select it directly from the list
- **First-time Configuration**: For first-time use, taking "Claude Code + Minimax" as an example, simply select `claude-minimax` in the TUI interface launched by x-cmd, enter your API Key, and press Enter to complete the configuration quickly

### Step 3: Connect to Feishu

After completing the above configuration, start the `claw` service with the following command to bridge Feishu messages with your selected AI Agent:

```bash
x claw start --feishu
```

After a successful connection, you can chat with it directly in your Feishu private chat window, making it your personal assistant for daily tasks.

## FAQ

### Q: Why is the AI sometimes slow to reply?

This is because x feishu uses an **Adaptive Polling** mechanism. To avoid hitting Feishu API rate limits and optimize resource usage, x feishu dynamically adjusts the message polling interval based on each group's recent activity:

| Group Activity | Time Since Last Message | Polling Interval |
| --- | --- | --- |
| Active | Within 1 minute | 2 seconds |
| Normal | Within 5 minutes | 10 seconds |
| Inactive | Over 5 minutes | 30 seconds |
