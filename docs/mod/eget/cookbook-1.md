---
url: /mod/eget/cookbook-1.md
---
# The Must-Have Open Source AI Tools of 2026 — All Installed with x eget

It's 2026, and AI coding tools are everywhere. Claude Code, Codex CLI, OpenCode — they've become daily drivers for a lot of developers. The tools themselves are great, but after using them for a while, a few pain points start to surface: tokens burning too fast, juggling multiple agents at once, and never quite knowing what each agent is up to. Below, let's look at the tools that tackle these specific pain points:

```bash
eval "$(curl https://get.x-cmd.com)"
x eget use rtk
x eget use abtop
x eget use ogulcancelik/herdr
```

## rtk: Every AI-Powered Developer Should Install This

[rtk-ai/rtk](https://github.com/rtk-ai/rtk), 68k stars.

```bash
x eget use rtk
```

Put simply, it's a CLI proxy — it sits between your AI agent and the shell, compressing command output before passing it to the model.

Picture this: you ask Claude Code to help debug something. It runs `ls`, `cat`, `grep`, `git diff`, `cargo test`, one after another. Every command's output gets stuffed into the context window, and most of it is noise the model doesn't need. rtk intelligently filters and compresses those outputs. The official number is 60–90% token savings.

From my own experience, **the token savings are nice, but the real win is faster responses**. When the context window isn't crammed full, the agent replies noticeably quicker and is less likely to "forget" earlier context mid-conversation. This is especially noticeable with Rust projects — `cargo test` error logs can run hundreds of lines, and rtk strips it down to what actually matters.

It's a single Rust binary with sub-10ms overhead, supporting filtering rules for over 100 commands. That covers pretty much every CLI tool you'd reach for in day-to-day development.

## abtop: See What Your Agents Are Doing at a Glance

[graykode/abtop](https://github.com/graykode/abtop), 3,200+ stars.

```bash
x eget use abtop
```

If you've used btop or htop, abtop's interface will feel right at home — same TUI style, except it's monitoring your AI agent sessions instead of system processes.

It automatically discovers running Claude Code, Codex CLI, and OpenCode sessions on your machine, then displays each agent's token usage, context window remaining ratio, rate limit status, child processes, and occupied ports — all in real time.

I first installed it because I had three Claude Code windows going at once — one refactoring the backend, one building the frontend, and one fixing CI config. Switching between them, I'd quickly lose track of which one was waiting for input, which was rate-limited, and which had already finished. abtop consolidates all of that into one screen. Agent status is immediately clear: working, waiting for input, rate-limited, complete.

## herdr: tmux for AI Agents

[ogulcancelik/herdr](https://github.com/ogulcancelik/herdr), 10k+ stars.

```bash
x eget use ogulcancelik/herdr
```

If abtop helps you _see_ all your agents, herdr helps you _manage_ them. It's a terminal-based agent multiplexer — think of it as tmux, but for agents.

Each agent runs in its own real terminal panel (not an emulated pseudo-terminal, so even full-screen TUIs render correctly), with a sidebar that marks each agent's status: 🔴 blocked / 🟡 working / 🔵 complete / 🟢 idle. You can split panes, use tabs and workspaces, and drag with the mouse — just like tmux.

What sold me on herdr is **session persistence**. Close your terminal, shut your laptop — the agents don't die. A background server keeps running, and you can reconnect from another terminal (or even over SSH from your phone) and pick up right where you left off, with all agent state intact. For long-running tasks like large-scale refactors, you don't have to live in fear of your terminal connection dropping.

Unlike a lot of agent management tools, herdr isn't a GUI app. It's a single Rust binary (around 10MB), no Electron shell, no OS restrictions, no account registration, no telemetry. It runs in your terminal and feels as natural as using tmux.

## x eget: Installing Open Source AI Tools

You probably noticed something: all three tools share the exact same install command pattern — `x eget use` followed by a repo name.

[x eget](https://x-cmd.com) does something simple: it grabs the author's pre-compiled binary from the official GitHub / GitLab / Codeberg Release page, extracts it, and drops it into `~/.local/bin`. It solves a real problem: **a lot of fast-rising new tools haven't made it into Homebrew or apt yet, and waiting for package manager inclusion can take weeks or even months**. x eget pulls straight from the official release, so you're running the latest version the day an AI tool ships.

Another thing I value: GitHub downloads are often painfully slow from certain network environments. When a download stalls, `x eget` automatically falls back to x-cmd's accelerated hosting — no need to configure proxies or mirrors yourself.

Day-to-day usage comes down to two commands:

- `x eget use <repo>` — installs to `~/.local/bin`
- `x eget upgrade --all` — upgrades every tool installed via x eget to the latest version with a single command

Best of all, x eget is a submodule within the x-cmd toolset, implemented in pure shell — no sudo, zero dependencies. It works whether you're on your local machine, a server, in a container, or in a CI pipeline.

## Wrapping Up

These four tools are my current setup: rtk for token savings, abtop for monitoring, herdr for agent management, and x eget to handle the installations. If you haven't tried them yet, give them a spin.

```bash
eval "$(curl https://get.x-cmd.com)"
x eget use rtk
x eget use abtop
x eget use ogulcancelik/herdr
```
