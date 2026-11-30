---
url: /mod/openclaw/cookbook-3.md
---

# Configuration 2: Connect Your OpenClaw to Social Software 🦞

::: danger ⚠️ Security Alert
OpenClaw (formerly Clawdbot) and agent-related features may pose certain risks.<br>To prevent agents from going out of control or running continuously, X-CMD provides the "last resort" tool [`x gram`](https://x-cmd.com/mod/gram).

This tool can act as an "emergency brake" and perform the following operations:
- Forced Shutdown: Immediately terminate all related agent processes;
- Data Preservation: Archive the agent's memory data;
- Thorough Cleanup: Clear the original running directory, eliminating the risk of automatic recovery.

Related reading: [[0201] Do not use clawdbot openclaw on root! x-cmd releases 0.7.15, one command to kill all running Agents](https://x-cmd.com/blog/260201)
:::

Congratulations, you've reached the final configuration step. This one might require a bit of patience.

The core of OpenClaw is a **Gateway**. Regardless of which software you connect, all information will ultimately converge and be processed by this gateway.

For ease of getting started, we recommend WhatsApp and Telegram first; if you are accessing from mainland China, then Feishu (Lark) and WeChat Work are recommended.

## 1. Social Platform Selection Guide

From the perspective of ease of use and feature richness, we have made a horizontal comparison of popular channels:

| Social Software | Configuration Difficulty | Independent Server | Notes |
| --- | --- | --- | --- |
| **WhatsApp** | ⭐ (Scan to use) | Not required | This is the simplest configuration method -- Note: Not available in mainland China |
| **Telegram** | ⭐⭐ (Requires bot configuration) | Not required | Once this bot is configured, you can derive many more ways to play with x-cmd and other agents later, highly recommended -- Note: Not available in mainland China |
| **Discord** | ⭐⭐⭐ (Developer mode) | Not required | Requires creating a Discord application, obtaining a Bot token, and configuring it accordingly |
| **Feishu (Lark)** | ⭐⭐⭐ | Not required | Requires installing plugins and backend configuration. This is the best configuration method in mainland China, highly recommended |
| **WeChat Work** | ⭐⭐⭐⭐ | **Required** | Requires backend configuration, which is more complex |
| **iMessage** | ⭐⭐⭐ | Not required | Note: You need two iMessage accounts to complete the configuration |

![Create a bot application](/image/mod/openclaw.5_2.webp)

We have created tutorials for the most commonly used apps:

- [Connect to WhatsApp](/mod/openclaw/cookbook-4.md)
- [Connect to Telegram](/mod/openclaw/cookbook-5.md)
- [Connect to Feishu (Lark)](/mod/openclaw/cookbook-6.md)

Our tutorials are continuously being updated. You can choose the method that suits you. More software connection methods will be updated later.

## 2. Core Concepts: The "Unwritten Rules" You Must Know

Before you start configuring, please understand the following design logic of OpenClaw:

### 🔒 Secure Pairing

To prevent your bot from being bothered by strangers, OpenClaw enables **pairing mode** by default.

*   **First Contact**: When you send a message to the bot for the first time on a new channel (e.g., Telegram), it will return a pairing code.
*   **Authorization Confirmation**: You need to run `openclaw pairing approve <channel> <code>` on the OpenClaw host machine to establish the connection.

![Secure Pairing](/image/mod/openclaw.5_4.webp)

### 🤖 Independent Conversations vs. Group Chat Isolation

*   **Private Messages (DMs)**: By default, they share the Agent's `main` session.
*   **Group Chats (Groups)**: Each group has an independent session ID to prevent context confusion.
*   **Mention Response**: In group chats, OpenClaw usually needs to be **@mentioned** to reply, avoiding spamming.

## FAQ

### Q1: Can I only choose one social software?

No, you can configure multiple social software. OpenClaw refers to each different social software connection as a channel.

### Q2: Why isn't my bot responding to me?

Please troubleshoot in the following order:

1.  **Run `openclaw doctor`**: This is the best self-diagnosis tool and can find most configuration errors.
2.  **Check Intent**: If it's Discord, check if Message Content Intent is enabled.
3.  **Check Pairing**: See if the terminal is waiting for you to enter `pairing approve`.

### Q3: Can I use it without configuring social software?

Yes, you can send messages to the bot directly through OpenClaw's backend. However, you need to configure a password, and if it's on a public or insecure network, it's best to configure SSL. Please refer to Configuration 1 for details.
