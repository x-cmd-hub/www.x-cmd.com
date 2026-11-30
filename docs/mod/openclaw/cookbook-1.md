---
url: /mod/openclaw/cookbook-1.md
---

# Quick Install openclaw

::: danger
⚠️ Security Notice
OpenClaw (formerly known as Clawdbot) and its agent-related features may carry certain risks. To prevent agent runaway or continuous operation, X-CMD provides a "last resort" tool [`x gram`](https://x-cmd.com/mod/gram).

This tool serves as an "emergency brake" and can perform the following actions:
- Force circuit breaker: Immediately terminate all related agent processes
- Data preservation: Archive the agent's memory data
- Complete cleanup: Clear the original runtime directory to eliminate the risk of automatic recovery

Related reading: [[0201] Don't use clawdbot openclaw on root! x-cmd releases 0.7.15, one command to kill all running Agents](https://x-cmd.com/blog/260201)
:::

## Quick Preview

```bash
# If you haven't installed x-cmd, run this command
eval "$(curl https://get.x-cmd.com)"

# If you're on macOS but don't have brew, you can install brew first
x install brew

# Install openclaw and the latest versions of commands and environments required for common skills
x openclaw --install
```

## Detailed Explanation

### If you haven't installed x-cmd, just open your terminal:

x-cmd is a one-stop command-line toolkit with powerful features for both human users and AI. It also simplifies the installation methods for many tools.

```bash
eval "$(curl https://get.x-cmd.com)"
```

::: tip
If you still don't know how to install, please refer to https://x-cmd.com/start
:::

Note that you may need a newer version of x-cmd to have the openclaw module, please run:

```bash
x upgrade beta
```

### Install clawdbot/openclaw

To better use clawdbot/openclaw, we created the openclaw module. Users can install and use it with one click:

```bash
x openclaw --install
```

![openclaw-install](/image/mod/openclaw.1_1.webp)

::: warning
This command installs not only openclaw but also common command tools required to run openclaw, such as communication tools, etc. Additionally, if you're on macOS, it will call brew to install macOS-specific tools
:::

If you don't have brew, you can run `x i brew` to quickly install brew:

![install-brew](/image/mod/openclaw.1_2.webp)

## Next Step -- Configuration

::: info
Don't worry, this is also simple, it just requires more patience
:::
