---
url: /mod/openclaw/cookbook-6.md
---

# Configure Feishu Bot

::: danger ⚠️ Security Warning
OpenClaw (formerly Clawdbot) and its Agent-related capabilities may carry inherent risks.<br>
To prevent Agents from running out of control or persisting unexpectedly, X-CMD provides a "fail-safe" tool: [`x gram`](https://x-cmd.com/mod/gram).

This tool acts as an "emergency brake" capable of the following:
- Forced Termination: Immediately kills all related Agent processes;
- Data Preservation: Archives the Agent's memory data;
- Deep Cleanup: Removes the original execution directory to eliminate the risk of auto-recovery.

Related Reading: [[0201] Do not run OpenClaw as root! X-CMD v0.7.15 released: Kill all running Agents with a single command](https://x-cmd.com/blog/260201)
:::

This tutorial will guide you through setting up an OpenClaw environment from scratch, integrating the `@m1heng-clawd/feishu` plugin to connect Feishu with OpenClaw, allowing you to control OpenClaw directly from Feishu.

## (Step One) Create a Feishu Bot

1. Access the Feishu Developer Console

https://open.feishu.cn/document/develop-an-echo-bot/introduction

2. Create and publish a bot application

![Create a bot application](/image/mod/openclaw.6_1.webp)

3. View the application to get AppID and App Secret

![Get AppID and App Secret](/image/mod/openclaw.6_2.webp)

4. Record the AppID and App Secret for later use

![Record AppID and App Secret](/image/mod/openclaw.6_3.webp)

## (Step Two) Install and Configure OpenClaw

```bash
x openclaw --install
```

Enter OpenClaw's interactive initialization configuration

```bash
openclaw onboard
```

Only set the AI model to be used

![Initialization configuration](/image/mod/openclaw.6_4.webp)

Select "Skip for now" for the chat channel

![Select chat channel](/image/mod/openclaw.6_5.webp)

Add other configurations as needed

After completing the initialization configuration, go to the web Chat interface and send a message to test if the AI model is working correctly.

![Initialization configuration complete, enter Web UI](/image/mod/openclaw.6_6.webp)

PS: If the above selection UI does not appear, it means the service failed to start. You can execute the following command to manually start the service and view logs:

```bash
openclaw gateway --port 18789 --verbose
```

Send a message in the terminal or on the web to test if the configured AI model is working correctly.

![Send a message to test if the AI model is working correctly](/image/mod/openclaw.6_7.webp)

## (Step Three) Install the `@m1heng-clawd/feishu` plugin and add the Feishu channel

```bash
openclaw plugins install @m1heng-clawd/feishu
```

Configure the obtained AppID and App Secret

```bash
openclaw config set channels.feishu.appId "cli_xxxxx"
openclaw config set channels.feishu.appSecret "your_app_secret"
openclaw config set channels.feishu.enabled true
```

![Configure Feishu bot parameters](/image/mod/openclaw.6_8.webp)

Restart to apply the changes

```bash
openclaw gateway restart
```

Find the bot application in Feishu and start a chat

![Find the bot application in Feishu and start a chat](/image/mod/openclaw.6_9.webp)

![Start a chat](/image/mod/openclaw.6_10.webp)

Finally, here are some commonly used commands:

```bash
openclaw gateway                 # Start service
openclaw gateway stop            # Stop service
openclaw gateway restart         # Restart service
```
