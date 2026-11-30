---
url: /mod/openclaw/cookbook-5.md
---

# Configure Telegram Bot

::: danger ⚠️ Security Warning
OpenClaw (formerly Clawdbot) and its Agent-related capabilities may carry inherent risks.<br>
To prevent Agents from running out of control or persisting unexpectedly, X-CMD provides a "fail-safe" tool: [`x gram`](https://x-cmd.com/mod/gram).

This tool acts as an "emergency brake" capable of the following:
- Forced Termination: Immediately kills all related Agent processes;
- Data Preservation: Archives the Agent's memory data;
- Deep Cleanup: Removes the original execution directory to eliminate the risk of auto-recovery.

Related Reading: [[0201] Do not run OpenClaw as root! X-CMD v0.7.15 released: Kill all running Agents with a single command](https://x-cmd.com/blog/260201)
:::

This tutorial will guide you through setting up an openclaw environment from scratch and binding a Telegram bot as the chat entry point.

## (Step One) Create a Telegram Bot

1. Add [BotFather](https://t.me/botfather) channel

2. Send the /newbot command and follow the prompts to set the bot's name and username (must end with "bot").
- After successful creation, BotFather will provide an API Token. Copy and save it.

![BotFather](/image/mod/openclaw.5_1.webp)

## (Step Two) Install and Configure openclaw

```bash
x openclaw --install
```

Enter openclaw's interactive initialization configuration

```bash
x openclaw onboard
```

Only set the AI model to be used

![Initialization Configuration](/image/mod/openclaw.6_4.webp)

Select "Telegram" as the chat channel and enter the Telegram bot token.

![Select Telegram chat channel](/image/mod/openclaw.5_2.webp)

Add other configurations as needed.

After completing the initialization configuration, go to the web Chat interface and send a message to test if the AI model is working correctly.

![Initialization configuration complete, enter Web UI](/image/mod/openclaw.6_6.webp)

PS: If the above UI selection does not appear, it means the service failed to start. You can execute the following commands to manually start the service and display logs.

```bash
# If it doesn't start normally, run the following command
x openclaw gateway --port 18789 --verbose # Closing the terminal will also stop the service

# Start the service in the background
x openclaw gateway --port 18789 --verbose & # Closing the terminal will keep the service running
```

Send a message in the terminal or on the web to test if the configured AI model is working correctly.

![Send message to test if AI model is working correctly](/image/mod/openclaw.6_7.webp)

## Pair Telegram bot with openclaw

- By default, the openclaw bot is not a public bot. It needs to be paired via messages before it can be used normally.
1. Send /start in the Telegram bot chat. The bot will return a pairing code. Run the following command according to the prompt.
```bash
openclaw pairing approve telegram <code>
```
![Telegram pairing code](/image/mod/openclaw.5_3.webp)

![openclaw pairing result](/image/mod/openclaw.5_4.webp)

2. All steps are now complete. You can start happily communicating with the AI bot.

![Start Chatting](/image/mod/openclaw.5_5.webp)


Finally, here are some commonly used commands:

```bash
openclaw gateway                 # Start service
openclaw gateway stop            # Stop service
openclaw gateway restart         # Restart service
```
