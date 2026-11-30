---
url: /mod/claw/cookbook-5.md
---

# Connect Telegram to AI Agent

`x telegram` provides Telegram bot access. With `x claw`, you can interact with AI Agents directly from Telegram.

## Create Telegram Bot

1. Add [BotFather](https://t.me/botfather) channel

2. Send the /newbot command and follow the prompts to set the bot's name and username (must end with "bot").
- After successful creation, BotFather will provide an API Token. Copy and save it.

![BotFather](/image/mod/openclaw.5_1.webp)

## Initial Setup

Configure token:

```bash
x telegram init
```

## Start the Service

```bash
x telegram bot service start
```

The service runs in the background.

## Start Claw

```bash
x claw start
```

## Start Using

Send a message to the bot in Telegram. `x claw` automatically receives, processes, and replies through Claude Code.
