---
url: /start/cs-student.md
---

# Getting Started Guide for CS Enthusiasts

## Why Use the Command Line

::::ul
:::li Integrate Diverse Capabilities
When you only need to do one thing for a long time, you just need to be familiar with the business's graphical user interface; but when handling multiple businesses:

For example, during development for testing purposes, you need to set domain pointing in Alibaba Cloud DNS to a Tencent Cloud test server. You can open two web pages separately, log in, find the corresponding pages, and then set.

But if you're familiar with the command line, you can directly check the test server IP with one command, set domain resolution with a second command, and check if domain resolution is effective with a third command
:::

:::li Commands as Code
Once written correctly, they can basically be migrated to different environments:

- Can combine a series of commands into scripts
- Using Thanos's Infinity Gauntlet as an analogy: each command is a gem, and the Infinity Gauntlet is x-cmd. The difference is that x-cmd will also help you automatically acquire gems through its built-in package manager
:::
::::

## Why Use x-cmd

x-cmd is the crystallization of experience gained from years of work observation, with goals:

::::ul
:::li Cross-Environment Rapid Response
At different stages, engineers need to respond quickly to development, deployment, debugging, and operations requirements in vastly different environments:

- **Different Systems**: macOS development environment, Ubuntu servers, alpine container images, Windows on-site demo environments
- **Different Shells**: zsh development environment, bash servers, many containers (alpine type) can only use ash
- **Container Environments**: Container systems are generally more trimmed. Although it's best to view through logs and container monitoring tools, logs are never enough when problems occur, sometimes still need to log into containers for debugging
- **No External Network**: Servers are on internal networks
- **Different Regional Networks**: Servers on Alibaba Cloud China, development environment on AWS international
- **No Privilege Environment**: On customer servers, every system-level change needs careful consideration; for example, apt install triggering dependency updates that cause crashes would have unacceptable consequences
:::

:::li Rapid Script Deployment
Some scripts need to be deployed quickly in different environments:

- These scripts are鸡肋 (jīlèi - chicken ribs: tasteless but wasteful to discard). Going through the release process is too exaggerated, management costs are high, but a way is needed to quickly use them on different computers
- Although it seems unimportant, at critical moments it can hit the mark and kill with one strike, like Huang Yaoshi's "Flicking Finger Divine Skill" (tánzhǐ shéntōng)
- Also, it still can't be made public
:::
::::

## Now, Let's Begin

For the best experience, Linux/Mac is recommended; if using Windows, WSL is recommended. git-bash will have some efficiency loss.

```bash
# Install
eval "$(curl https://get.x-cmd.com)"
```

Considering everyone is new to the command line, tutorials will lean toward user interaction, making full use of AI for exploration.

## Basic Usage

### First, Play a Game

Before starting, play some Tetris:

```bash
x shtris
```

## Back to the Topic — x-cmd's Package Management

x-cmd uses shell and awk internally to accomplish many functions, but many functions require third-party open source packages. For this, x-cmd comes with a package manager containing 536 powerful modern command-line tools. Unlike shtris which uses shell, most packages are binary tools.

For example, command-line tools to check current disk:

```bash
x yazi  # File manager
x duf   # Check current disk, modern replacement for du
x dust  # File viewing alternative to system native du
x smart # Check disk hardware data
```

More references at [pkg](/pkg/.md)

## x-cmd Package Manager's Primary Goal — Rapid Installation and Management of Script Engines

x-cmd can install, switch, and manage different development language runtimes:

```bash
x env use node=v20.11.1
node -v

x env use node=v19.9.0
node -v
```

This tool wasn't pioneered by x-cmd; when developing Java, sdkman was used for management, and when developing node/typescript, nvm was used for management.

On this basis, x-cmd can quickly execute code:

```bash
x python -c 'print("hello x-cmd")'

x node -e 'console.log("hello x-cmd")'
```

For daily use, implementing functionality in posix shell and awk isn't convenient; common script engines like python/js/lua are better choices.

:::details Why x-cmd Uses sh/awk Implementation {open}
1. Minimal startup time — this was the reason for abandoning node implementation
2. Shell and awk exist in all posix environments
3. Binary implementations are opaque during deployment; sh/awk scripts themselves can become quick reference manuals for senior users on target machines

x-cmd had early typescript/golang/rust/bash attempts; due to the above reasons, overcame many difficulties on sh/awk. The philosophy and design of posix shell/awk define x-cmd's form.
:::

## LLM

During x-cmd implementation, LLM suddenly emerged as very important — LLM became the most powerful gem in x-cmd's Infinity Gauntlet.

Public LLM CLI and local LLM application modules were provided early, but weren't immediately released because we were thinking about and trying to integrate, finding the most suitable usage pattern for command-line scenarios.

Currently recommend using gemini pro first, as the free version has fewer restrictions. Reference [gemini](/mod/gemini.md)

Need to apply for gemini's access-key.

Configure gemini:

```bash
x gemini --cfg init
```

Try chat:

```bash
# Try chat
@gemini how to check time in command line

# Try co
, what is my current user
```
