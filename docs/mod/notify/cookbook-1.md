---
url: /mod/notify/cookbook-1.md
---

# Not just notifications — let AI Agents proactively alert you

Your build has been running for hours, you switched to another window and forgot to check back. An AI Agent has been grinding away in the background for minutes, and you have no idea if it's done — one `x notify` command solves all of this.

`x notify` is a cross-platform desktop notification tool that works on macOS, Linux, and Windows / WSL. It auto-detects your system and calls the corresponding native notification backend (osascript / notify-send / PowerShell), popping up a system alert in any scenario.

But its real value goes beyond that — **letting AI Agents proactively notify you when tasks complete** — that's what `x notify` is really about.

## Quick Start

### Send a basic notification

Just pass the notification content. The title defaults to `X-CMD Notify`:

```bash
x notify "build finished"
```

### Customize the notification title

Use `--title` (or `-t`) to set a title that makes your notification instantly recognizable:

```bash
x notify --title "Build" "build finished"
```

### Use a custom icon

On Linux and Windows, you can specify an icon path with `--icon` (or `-i`):

```bash
x notify --icon /usr/share/icons/Adwaita/symbolic/status/dialog-warning.svg "task done"
```

## Let AI Agents Send Notifications

When an AI Agent runs a long task, you can't just stare at the terminal the whole time. The Agent finishes silently — no feedback loop — unless you proactively ask. `x notify` fills this gap: let the Agent pop a system notification when it's done, visible no matter which window you're in.

Any AI Agent with shell execution capability (OpenClaw, Claude Code, Cursor, Windsurf, etc.) can call `x notify` directly — no extra configuration needed.

### OpenClaw

Add a notification call at the end of an OpenClaw skill definition to get automatic alerts when tasks finish:

```text
After completing all steps, run the following command to send a notification:
x notify --title "OpenClaw" "Task {task_name} completed"
```

### Claude Code

Claude Code has shell tool access — just tell it in conversation:

```text
Generate this week's project report, and use x notify to alert me when done
```

Claude Code will automatically run `x notify --title "X-CMD Notify" "Weekly report generated"` at the end of the task.

For more automation, you can write hook rules in `CLAUDE.md` so Claude Code sends notifications by default after every long task. You can also embed notification logic directly in `/skill` definitions.

## FAQ

### Q: Why does `--icon` not work on macOS?

macOS `osascript display notification` does not support custom icon parameters. `--icon` is silently ignored on macOS. This flag only takes effect on Linux (notify-send) and Windows (PowerShell).

### Q: `notify-send` not found on Linux?

`notify-send` is part of the `libnotify` package. Install it per your distribution:

- Ubuntu/Debian: `sudo apt install libnotify-bin`
- Fedora: `sudo dnf install libnotify`
- Arch: `sudo pacman -S libnotify`

### Q: How do I make AI Agents (OpenClaw / Claude Code) send notifications?

Write `x notify` commands directly into the Agent's prompt or skill definition. When the Agent has shell tool access, it will automatically invoke the notification. Typical usage:

```bash
# Chained approach
x claude -p "long task" && x notify --title "Agent" "done"

# Inline approach (written in prompt)
After completing the task, run x notify --title "Agent Task" "Task completed"
```

### Q: What about special characters in messages (quotes, backslashes)?

Don't worry about it. `x notify` automatically escapes quotes and backslashes in `msg` and `title` to adapt to each platform's notification interface. Just pass the raw content — no manual handling needed.

### Q: Does it work under Windows WSL?

Yes. `x notify` sends native Windows notifications via PowerShell under WSL — works out of the box with no extra configuration.
