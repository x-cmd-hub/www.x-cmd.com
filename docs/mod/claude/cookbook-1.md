---
url: /mod/claude/cookbook-1.md
---

# Claude Code Quick Start Guide - x claude Tutorial

This guide will help you understand x claude's common features in minutes and quickly get started with Claude Code, experiencing the capabilities of an intelligent AI programming agent.

## 1. Zero Barrier! Auto-Install and Launch Claude Code

**You don't need to manually install Claude Code**. When you run the x claude command, x-cmd automatically detects whether Claude Code is installed in the current environment.
If not yet installed, x-cmd will automatically download, install, and configure it for you, with no manual operation required throughout the process. No need to manually deploy Node.js or handle dependency installation.

## 2. Model Freedom! Connect Claude, DeepSeek, Gemini, ChatGPT, Kimi, GLM, and More AI Models

### Connect Claude Official Models

Claude Code uses Anthropic's Claude series models (such as Claude Sonnet 4.5, Claude Opus 4.1, etc.) by default. Using these models requires logging into your Claude account.

- Login methods: When you first run x claude, the system will automatically prompt you to log in. You can choose either:
    * Claude.ai account (recommended): Suitable for individual subscription users. Simply log in with your Claude.ai account, no additional configuration needed.
    * Claude Console account: Suitable for developers and enterprise users. Log in via API Key, billed by actual usage, providing more flexible payment methods and higher usage quotas.

![1](/image/mod/claude.1_1.webp)

After login is complete, your credentials will be automatically encrypted and saved locally. No need to repeat login for subsequent use, the system will automatically read the saved credential information.

### Connect DeepSeek/Gemini and Other Models

Besides the Claude series models, x claude also supports connecting other AI models as the backend driver for Claude Code.

For example, you can easily switch Claude Code to use the DeepSeek model:
```bash
x deepseek init
x claude ds
```

![2](/image/mod/claude.1_2.webp)

After executing the above commands, Claude Code will automatically use the DeepSeek model for dialogue and programming assistance. Similarly, you can also connect Gemini, Kimi, Zhipu, and other models as needed.

For more detailed model connection methods, please refer to the corresponding documentation:
- [Connect GLM Model](/mod/claude/cookbook-2.md)
- [Connect DeepSeek Model](/mod/claude/cookbook-5.md)

## 3. Terminal Black Tech! Call x-cmd in Claude Code Dialogue

Claude Code has built-in terminal command execution capabilities. You can directly call `x` commands to perform system operations or scripts in the dialogue. Specific operations are as follows:

![3](/image/mod/claude.1_3.webp)

1. Use the `!` key in Claude Code dialogue to enter Bash mode (Bash mode).
2. Continue inputting the `x` command you want to execute (such as `x ip` command) in the dialogue box. After pressing Enter, Claude Code executes the command in the terminal environment and automatically incorporates the output into the dialogue context for further analysis, formatting, or processing.

You can also have Claude Code proactively call command line to complete tasks by mentioning x-cmd in the dialogue:

```bash
> Use x-cmd to get and analyze network interface information
```

Claude Code generates commands based on instructions, executes them, and returns structured results.

## 4. Extend AI Skills! Manage Claude Agent Skills with x-cmd

Claude Code supports the Agent Skills mechanism, allowing your Claude Code to better handle specific complex tasks through extended Skills, such as writing technical documents following brand guidelines, performing advanced data analysis, or reviewing code according to best practices. You can manage these Skills through the `skill` command of the `x claude` module. Here are common usage examples:

1. Query available professional skills (Skills): You can use the `x claude skill ll` command to query the list of Agent Skills shared by the **x-cmd platform and community**.
2. Add professional skills for Claude Code: After determining the needed skills, use the `x claude skill use` command to quickly install from remote repositories or local paths.

![4](/image/mod/claude.1_4.webp)

> Important: After installation is complete, please be sure to restart Claude Code to ensure the new Agent Skills are successfully loaded and activated.

For more content about `x claude skill`, please refer to the following article:
- [x claude skill - AI Agent Professional Skill Management](/mod/claude.md)
