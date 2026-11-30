---
url: /mod/claude/cookbook-9.md
---

# Claude Code Auto-Configure MCP Servers and Skill Packs - x claude create Complete Guide

## ✨ Core Features: One-Stop Environment Setup

`x claude cr` will automatically configure the following core components for you:

- 🔌 **MCP Servers**: Automatically install and configure the most practical Model Context Protocol servers.
- 🎯 **Skill Pack System**: Pre-install practical skill packs such as frontend design and skill creation to extend Claude's professional capabilities.
- 🛠️ **Development Toolchain**: Integrate Chrome DevTools, code analysis tools, etc., to create a complete development ecosystem.

## 🚀 Quick Start

### 1️⃣ Basic Environment: Ready with One Click

Run the following command in the project root directory to quickly set up a standard development environment:

```bash
x claude cr
```

This will automatically configure:
- 🐙 **GitHub MCP**: Directly read GitHub repository code, create PRs, and manage Issues in conversations.
- 🧠 **Memory MCP**: Give Claude long-term memory to remember your project specifications and preferences.
- 💭 **Sequential-thinking MCP**: Enable "deep thinking" mode, making AI steps more rigorous when handling complex logic.
- 📁 **Filesystem MCP**: Provide safer, more compliant local file operation capabilities.
- 🎨 **Skill Packs**: Pre-install frontend design and skill creation tools to make AI more business-aware.

### 2️⃣ Advanced Mode: Customize as Needed

If you're a full-stack developer or need specific toolchains, we also support more flexible configurations:

*   **Want browser control capabilities?** (Web scraping, UI testing)
    ```bash
    x claude cr --chrome
    ```
*   **Need deep code analysis?** (Use Serena engine for refactoring suggestions)
    ```bash
    x claude cr --serena
    ```
*   **Adults want it all?** (Install all available tools, build complete configuration)
    ```bash
    x claude cr --all
    ```

## ❓ Frequently Asked Questions (FAQ)

### Q1: If I've already configured Claude Code, will running this overwrite my configuration?

**Rest assured, it won't.** `x claude cr` uses an incremental configuration strategy. It will intelligently detect existing MCP servers and tools, **only installing missing parts**. Your original custom configurations will be preserved.

### Q2: What should I do if an error occurs during installation?

Usually, it's because basic dependencies (such as `npm` or `python`) are missing. `x claude cr` will attempt automatic repair, but if it fails, please check your network connection or permissions. You can also diagnose issues through `x claude doctor` (if this feature exists) or by viewing logs.

### Q3: How do I remove these configurations?

`x claude cr` focuses on "installation". If you want to remove an MCP server, you can use Claude Code's MCP management command:

```bash
x claude mcp remove <server-name>
```

Or manually edit configuration files for cleanup.

### Q4: What is Sequential-thinking? What's it for?

This is a powerful MCP tool. It forces Claude to perform structured logical reasoning in a hidden block before outputting code. **For complex refactoring tasks or algorithm problems, enabling this feature can significantly reduce AI hallucination rates and improve code accuracy.**
