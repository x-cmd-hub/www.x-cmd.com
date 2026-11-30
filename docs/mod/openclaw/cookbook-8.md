---
url: /mod/openclaw/cookbook-8.md
---

# Configure WxWork Robot

::: danger ⚠️ Security Warning
OpenClaw (formerly Clawdbot) and agent-related features may carry certain risks.<br>To prevent agents from running out of control or continuously executing, X-CMD provides a "last resort" tool called [`x gram`](https://x-cmd.com/mod/gram).

This tool serves as an "emergency brake" that can:
- Force circuit breaking: Immediately terminate all related agent processes;
- Data preservation: Archive the agent's memory data;
- Thorough cleanup: Remove the original running directory to eliminate any risk of automatic recovery.

Related reading: [[0201] Do NOT use clawdbot openclaw on root! x-cmd releases 0.7.15, one command to kill all running Agents](https://x-cmd.com/blog/260201)
:::

This tutorial will walk you through setting up OpenClaw from scratch, using the `@wecom/wecom-openclaw-plugin` plugin to connect WxWork and OpenClaw, enabling you to command OpenClaw directly from WxWork.

## (Step 1) Create a WxWork Smart Robot

1. In the WxWork client, click "Workbench" - "Smart Robot", then "Create Robot" - "Manual Creation", and select API mode to create

![Create Robot](/image/mod/openclaw.8_1.webp)
![Select API Mode to Create](/image/mod/openclaw.8_2.webp)

2. Choose to create using "Long Connection" mode, obtain the **Bot ID** and **Secret**, and save them for later use

![Select Long Connection and Get Credentials](/image/mod/openclaw.8_3.webp)

## (Step 2) Install and Configure OpenClaw

Most people have already installed and configured OpenClaw, so this won't be covered here. If you haven't installed or configured it yet, click the link below for instructions:

- [Initial Configuration](/mod/openclaw/cookbook-2.md)

## (Step 3) Add WxWork Channel

Configure the Bot ID and Secret you obtained

```bash
x qywx init
```

![Configure Robot](/image/mod/openclaw.8_4.webp)


Connect to WxWork

```bash
x openclaw --setup qywx
```

![Connecting to WxWork](/image/mod/openclaw.8_5.webp)


Send a message to your robot, and you will receive a configuration key. Then pair the robot using the following command:

```bash
x openclaw pairing approve wecom <pairing code>
```

![Pairing Success Confirmation](/image/mod/openclaw.8_6.webp)

After successful pairing, you can chat with your lobster

![Chatting with Lobster](/image/mod/openclaw.8_7.webp)
