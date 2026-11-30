---
url: /mod/claude/cookbook-11.md
---

# Claude Code Switch to Gemini 3.0 Model Tutorial - x claude router Configuration Guide

::: warning Important Notice
**claude-code-router is no longer functional.** Claude Code changed its internal authentication logic in version 2.x, but claude-code-router has not been adapted. The project's last code update was on 2026-01-06, and it appears to have been discontinued.

See [claude-code-router GitHub Issue](https://github.com/musistudio/claude-code-router/issues) for details.
:::

**`x claude router`** integrates [claude-code-router](https://github.com/musistudio/claude-code-router), allowing Claude Code to no longer be limited to Anthropic's models but to connect to Gemini 3.0.

## Step 1: Obtain Gemini API Key

To experience Gemini 3.0, you first need a key:

1.  Visit [Google AI Studio Platform](https://aistudio.google.com/app/api-keys) and log in with your Google account.
2.  Click **"Get API key"** to create a key.
    *   *Google provides a free tier for the Gemini series, sufficient to cover most personal developer Coding needs.*
    *   *Currently, there is no free tier for gemini-3-pro-preview in the Gemini API. You need to upgrade your Google account to a paid account to continue experiencing Gemini 3.0.*

## Step 2: Configure Routing Strategy

After obtaining the API Key, follow these steps to complete the configuration.

```bash
# 1. Configure Gemini API key
x gemini init
# You can also configure Gemini's API Key through x-cmd -> x gemini --cfg apikey="<your_api>"

# 2. Configure claude code to use Gemini 3.0 model
x claude router setup --gemini gemini-3-pro-preview
```

## Step 3: Launch Claude Code!

Everything is ready, now it's time to witness the "strongest on Earth" capabilities.

```bash
# Launch! Let Gemini 3.0 officially take over your Claude Code
x claude router code
```
