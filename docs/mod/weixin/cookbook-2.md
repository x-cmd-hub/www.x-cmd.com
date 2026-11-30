---
url: /mod/weixin/cookbook-2.md
---

# Connect WeChat to AI Agent

`x weixin` provides WeChat bot access. With `x claw`, you can interact with AI Agents directly from WeChat after logging in and starting the bot service.

## Login to WeChat Bot

First, log in to the WeChat bot account:

```bash
x weixin login
```

![x weixin login](/image/mod/weixin_login.webp)

After successful login, credentials are saved locally—no need to log in again for subsequent uses.

## Start the Service

Run the following command to start the WeChat bot service:

```bash
x weixin bot service start
```

The service runs in the background.

## Start Claw

Next, start the Claw service:

```bash
x claw start
```

## Start Using

Send a message to **WeChatClawBot** on WeChat. `x claw` automatically receives, processes, and replies through Claude Code.

![run](/image/mod/claw.1_3.webp)
