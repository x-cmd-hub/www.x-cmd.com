---
url: /mod/claw/cookbook-1.md
---

# Put Claude Code in Your WeChat — Let AI Work for You Anytime

Compared to openclaw, `x claw` has three significant advantages:

- **Lightweight & Efficient**: Built in pure bash, small footprint, no dependencies required — deploys quickly on servers and in containers
- **Safe & Secure**: No network ports exposed, no firewall configuration needed — eliminates security risks from the source
- **Official Subscription Compatible**: Safely use Claude Code, Gemini CLI, Codex, and other official subscription plans without risking account bans

## Quick Start

### Step 1: Connect to WeChat

```bash
x weixin login
```

![weixin](/image/mod/claw.1_2.webp)

A QR code will appear — scan it with WeChat to connect.

### Step 2: Start Claw

```bash
x claw start
```

### Step 3: Start Using

Simply send a message to Claude Code on WeChat, and `x claw` will automatically receive, process, and reply.

![run](/image/mod/claw.1_3.webp)

## FAQ

### Q: What if the service is interrupted unexpectedly?

`x claw` has a built-in auto-reconnect mechanism — it will resume receiving missed messages after service recovery with no data loss.

### Q: How do I view AI work records?

`x claw` saves every conversation and work result as Markdown files in the `memory/` directory of your local workspace — browse anytime for historical records.

### Q: Will using Claude Code or other official subscriptions get my account banned?

No. `x claw` invokes locally installed Claude Code, Gemini CLI, Codex, and other official commands to execute tasks — this constitutes normal use of these official tools and does not violate subscription agreements.

### Q: How do I configure Claude Code to use other models?

If you want Claude Code to use **DeepSeek V4** or other models, please [refer to the integration guide](/mod/claude/cookbook-5.md).

### Q: How do I switch to Codex or Kimi CLI as the Agent engine?

Run the interactive setup command:

```bash
x agent init
```

Follow the prompts to select your target engine and complete the switch.
