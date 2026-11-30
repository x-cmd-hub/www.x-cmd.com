---
url: /mod/claw/cookbook-4.md
---

# Connect WeChat Work to AI Agent

`x qywx` provides WeChat Work bot access. With `x claw`, you can interact with AI Agents directly from WeChat Work.

## Create WeChat Work Bot

1. In the WxWork client, click "Workbench" - "Smart Robot", then "Create Robot" - "Manual Creation", and select API mode to create

![Create Robot](/image/mod/openclaw.8_1.webp)
![Select API Mode to Create](/image/mod/openclaw.8_2.webp)

2. Choose to create using "Long Connection" mode, obtain the **Bot ID** and **Secret**, and save them for later use

![Select Long Connection and Get Credentials](/image/mod/openclaw.8_3.webp)

## Initial Setup

Configure credentials:

```bash
x qywx init
```

## Start the Service

```bash
x qywx abot service start
```

The service runs in the background.

## Start Claw

```bash
x claw start
```

## Start Using

Send a message to the bot in WeChat Work. `x claw` automatically receives, processes, and replies through Claude Code.
