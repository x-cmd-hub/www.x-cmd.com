---
url: /mod/codex/cookbook-1.md
---

# `x codex` - Zero Barrier to Use Codex, One Command to Connect DeepSeek/Kimi/Zhipu, Turn Your Terminal into an Intelligent Programming Assistant!

This guide will help you understand x codex's common features in minutes and quickly get started with OpenAI Codex, experiencing the powerful capabilities of an intelligent AI programming agent.

## 1. Zero Barrier! Auto-Install and Launch OpenAI Codex

::: tip
You don't need to manually install Codex
:::

**You don't need to manually install Codex**. When you run the x codex command, x-cmd automatically detects whether Codex is installed in the current environment.
If not yet installed, x-cmd will automatically download, install, and configure it for you, with no manual operation required throughout the process. No need to manually deploy Node.js or handle dependency installation.

## 2. Model Freedom! Connect ChatGPT, DeepSeek, Kimi, Zhipu, and More AI Models

### Connect ChatGPT Models

Codex uses ChatGPT series models (such as gpt-5-codex, gpt-5, etc.) by default. To use these models, you need to log in with a ChatGPT account or configure an API Key.

Login method: When you first run x codex, the system will automatically prompt you to log in. You can choose either of the following methods:

::::ul
:::li ChatGPT Account Login
Suitable for ChatGPT Plus or Team subscription users. Simply log in with your ChatGPT account, no additional configuration needed
:::

:::li API Key Connection
Suitable for developers and enterprise users. Billed by actual usage, can provide higher concurrency and call quotas
:::
::::

![1](/image/mod/codex.1_1.webp)

After login is complete, your credentials will be automatically encrypted and saved locally. No need to repeat login for subsequent use, the system will automatically read the saved credential information.

### Connect DeepSeek/Kimi and Other Models

::: warning Important Notice
Starting from Codex v0.80.0+, Codex uses the Responses API as the sole inference interface and no longer supports the chat/completions API. If your target model does not support the Responses API (such as DeepSeek), please use one of the following solutions:

1. **Downgrade Version**: Use `x env use codex=v0.80.0` to downgrade to an older version
2. **Alternative**: Use Claude Code with your target model

Related Discussions:
- [x-cmd/issues/363](https://github.com/x-cmd/x-cmd/issues/363)
- [openai/codex/discussions/7782](https://github.com/openai/codex/discussions/7782)
:::

Besides ChatGPT series models, x codex also supports connecting other AI models as the backend driver for Codex.

For example, you can easily switch Codex to use the DeepSeek model:
```bash
x deepseek init
x codex ds
```

![2](/image/mod/codex.1_2.webp)

After executing the above commands, Codex will automatically use the DeepSeek model for dialogue and programming assistance. Similarly, you can also connect Kimi, Zhipu, and other models as needed.

::: info
For more detailed model connection methods, please refer to the corresponding documentation
:::

For more detailed model connection methods, please refer to the corresponding documentation:
- [Connect DeepSeek Model](/mod/codex/cookbook-2.md)

## 3. Extend AI Skills! Manage Codex Agent Skills with x-cmd

Codex officially supports the Agent Skills mechanism, allowing your Codex to better handle specific complex tasks through extended Skills, such as writing technical documents following brand guidelines, performing advanced data analysis, or reviewing code according to best practices. You can manage these Skills through the `skill` command of the `x codex` module. Here are common usage examples:

1. Query available professional skills (Skills): You can use the `x codex skill ll` command to query the list of Agent Skills shared by the **x-cmd platform and community**.
2. Add professional skills for Claude Code: After determining the needed skills, use the `x codex skill use` command to quickly install from remote repositories or local paths.

For more content about `x codex skill`, please refer to the following article:
- [x codex skill - AI Agent Professional Skill Management](/mod/codex.md)
