---
url: /mod/get-started.md
---

# What is a mod (Module) in x-cmd

In **X-CMD**, functionality is organized into **modules (mod)**. Each module represents an independent functional unit with relatively clear input and output. Users do not need to focus on the internal implementation logic; they can simply use a straightforward calling method. For example:

```bash
x path   # Open the PATH management TUI tool provided by X-CMD
x ip     # Get local and public IP addresses
x ascii  # View the ASCII encoding table
```

This design allows users to flexibly combine modules like "building blocks" to quickly construct workflows suited to their needs.

---

**Both humans and AI Agents can invoke these modules through a single `x <mod>` interface. This design is especially important in the age of AI:**

::::ul
:::li A Shared Language for Humans and AI
Traditional CLI tools vary wildly in syntax and argument conventions — hard for humans to memorize, easy for AI to get wrong.<br>
`x <mod>` provides a unified grammar that both humans and AI Agents can understand and use — the same command can be typed by hand or generated and executed by AI, no translation needed.
:::

:::li Auto-Install on Demand, Zero Manual Setup
AI Agents frequently need tools like jq, python, or ffmpeg to complete tasks. If they're not installed, the task stalls.<br>
X-CMD modules automatically download the required tools on first invocation — no root privileges needed. AI doesn't have to figure out "how to install"; it just works.
:::

:::li Cross-Platform Consistency
The same `x <mod>` command behaves identically on macOS, Linux, and containers.<br>
For AI, this means generating a command once and running it anywhere — no platform-specific logic required.
:::

:::li Batteries Included
A single install script unlocks 100+ modules: cloud API calls, package management, Git operations, data processing, and more.<br>
Give an AI Agent a fresh machine, install X-CMD, and it has a complete toolchain — no need to install and configure tools one by one.
:::
::::

## Module Classification and Functionality

The modules provided by X-CMD can roughly be divided into the following categories:

::::ul
:::li AI Agents & Large Models
Invoke mainstream large models, local inference engines, or run AI Agents for coding tasks directly from the command line.

- **AI Agents**: [openclaw](/mod/openclaw), [claude](/mod/claude), [codex](/mod/codex)
- **Cloud Large Models**: [openai](/mod/openai), [gemini](/mod/gemini), [moonshot](/mod/moonshot)
- **Local Large Models**: [llmf](/mod/llmf), [ollama](/mod/ollama), [whisper](/mod/whisper)
:::

:::li Basic Functions and Encapsulation
These modules provide common **shell/awk basic functions** that facilitate script writing and daily development.

- **String Processing**: [str](/mod/str) module
- **Test Assertions**: [assert](/mod/assert) module
:::

:::li System Command Enhancement
Enhance and modify existing system tools to make them more intuitive and user-friendly.

- **Package Management Enhancements**: [apt](/mod/apt), [apk](/mod/apk), [dnf](/mod/dnf), [pacman](/mod/pacman), [brew](/mod/brew)
- **System Tool Enhancements**: such as [ps](/mod/ps), [id](/mod/id)
- **Compression and Decompression**: [z/uz](/mod/zuz)
:::

:::li Command-Line Tool Download and Enhancement
X-CMD provides a unified mechanism for obtaining and extending existing tools:

- **Enhancements Based on pkg**: such as [jq](/mod/jq), [python](/mod/python), [ffmpeg](/mod/ffmpeg)
- **Enhancements Based on Official Scripts**: such as [asdf](/mod/asdf), [brew](/mod/brew)
:::

:::li Lightweight Cloud Service Client
Lightweight clients implemented with shell/awk/curl for quickly invoking cloud services or APIs.

- **Code Hosting**: [GitHub](/mod/gh), [Gitee](/mod/gt), [GitLab](/mod/gl)
- **Cloud Services**: [gddy](/mod/gddy) for GoDaddy, [bwh](/mod/bwh) for Bandwagon
- **SaaS/Data Services**: [shodan](/mod/shodan), [hn](/mod/hn), [cht](/mod/cht), [tldr](/mod/tldr)
:::

:::li Modules for Development, Testing, and Operations
These modules are aimed at professional users, covering various aspects from environment management to terminal beautification:

- **Development Tools**: [git](/mod/git), [gitconfig](/mod/gitconfig), [githook](/mod/githook)
- **Environment Management**: Privilege-free installation package management tools [pkg](/pkg/), [env](/mod/env)
- **Operations and Beautification**: Terminal theme modules for multi-server environments [theme](/mod/theme)
- **Auxiliary Tools**: [ascii](/mod/ascii)
:::
::::
