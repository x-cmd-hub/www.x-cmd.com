---
url: /mod/claw/cookbook-3.md
---

# Connect to Feishu Group Chats

This guide helps you quickly configure and start Feishu group chat monitoring. Follow the steps below to connect the bot to a Feishu group, and choose between **private chat commands** or **terminal commands** to control monitoring based on your preference.

## Prerequisites

Before starting group chat monitoring, make sure the following requirements are met:

- **Bot is added to the group chat**: First, add the bot to the Feishu group you want to monitor
- **App has the "Receive all messages in group" permission**: Apply for the `im:message.group_msg` app permission in the [Feishu Developer Console](https://open.feishu.cn/app)

![feishu scope](/image/mod/claw.2_2.webp)

Once the prerequisites are in place, you can choose one of the two methods below:

## Activate Group Chat Monitoring via Private Chat

> 💡 **Prerequisite for this method**: x claw must be running in the background with at least one IM platform connected — the private chat channel isn't limited to Feishu. You can send the command in **WeChat / Feishu / Telegram / WeChat Work** private chat to activate Feishu group monitoring. Setup guides: [WeChat](/mod/claw/cookbook-1.md) · [Feishu](/mod/claw/cookbook-2.md) · [WeChat Work](/mod/claw/cookbook-4.md) · [Telegram](/mod/claw/cookbook-5.md).

Just send it a command in private chat and it will open the channel in the background:

- **Enable monitoring for a specific group**: Tell it `"Help me enable monitoring for [Dev Tech Group]"`
- **Enable monitoring for all groups**: Tell it `"Enable monitoring for all my Feishu groups"`

## Manage Group Chat Connections via Terminal

If you prefer precise control from the local or server terminal, follow these steps:

### Step 1: Connect Group Chats

Based on your needs, choose the corresponding command:

- **Connect a specific group chat**:

```bash
# 1. Get the group ID (starts with oc_)
x feishu group ls
# 2. Replace the ID below with the one you just found, then run
x claw connect feishu:oc_xxx
```

- **Connect all group chats**:

```bash
x claw connect feishu:groups

```

### Step 2: Start or Check the Service

- **If `x claw` is not yet running**, run: `x claw start`
- **If `x claw` is already running**: No need to restart — go straight to the Feishu group and test the bot's response.

## FAQ

### Q: Why is the AI sometimes slow to reply?

This is because x feishu uses an **Adaptive Polling** mechanism. To avoid hitting Feishu API rate limits and optimize resource usage, x feishu dynamically adjusts the message polling interval based on each group's recent activity:

| Group Activity | Time Since Last Message | Polling Interval |
| --- | --- | --- |
| Active | Within 1 minute | 2 seconds |
| Normal | Within 5 minutes | 10 seconds |
| Inactive | Over 5 minutes | 30 seconds |
