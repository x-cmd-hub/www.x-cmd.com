---
url: /mod/claude/cookbook-10.md
---

# Claude Code Connect to Moore Threads Domestic GPU Tutorial - x claude mthreads Configuration Guide

## 🤔 Why Choose `x claude mthreads`?

1.  **🇨🇳 Domestic Independent and Controllable**: MTT S5000 domestic GPU provides full-precision computing capabilities, deep optimization of software and hardware collaboration, no more worries about computing power "bottlenecks".
2.  **⚡ High Cost-Performance**: Limited-time 30-day free trial, daily limit of 100 developers; subsequent package prices are only 1/3 of Claude Pro, with usage more than 3 times.
3.  **🧠 Programming Model**: GLM-4.7 model ranks in the first tier of the Code Arena leaderboard, optimized specifically for code scenarios.
4.  **🔧 Zero Barrier Access**: Say goodbye to tedious configuration, no need to study environment variables or Base URL, complete adaptation in 10 seconds.

## 🚀 Quick Start

You don't need to configure complex proxies or manually edit `config` files, just follow these steps:

### 1️⃣ Configure Moore Threads API Key

After obtaining the [Moore Threads API Key](https://code.mthreads.com/), you don't need to manually modify complex configuration files. Simply use `x-cmd`'s interactive command to complete environment initialization.

```bash
# Configure mthreads API key
x mthreads init
```

- **Interactive Configuration**: The system will prompt you to enter the API Key you just obtained and set the AI model to use (such as glm-4.7).

- **Automatic Save**: x-cmd will automatically configure the key securely into global environment variables for subsequent calls by `x claude` and mthreads-related modules.

### 2️⃣ One Command Opens a New World

Enter directly in the terminal:

```bash
x claude mt
```

Once setup is complete, it will automatically complete all adaptation work for you (including dependency installation and environment configuration) and directly launch the familiar Claude Code interface.

### 3️⃣ Start Coding!

Now you can give it commands as usual:
*   "Help me refactor this Python project and optimize performance bottlenecks."
*   "Based on the latest Chinese technical documentation, help me write a module."
*   "Analyze potential issues in this code and explain in Chinese."

You'll find that it not only responds quickly but also that GLM-4.7's comprehension capabilities in Chinese programming scenarios are very accurate.

## ❓ Frequently Asked Questions (FAQ)

### ❌ Q1: Will using x claude mt affect Claude Code's original functionality?

No. The essence of `x claude mt` is replacing the underlying inference engine (Model Backend). Claude Code's powerful Agent capabilities (such as reading files, executing test commands, searching code) are still retained, it just now follows the GLM-4.7 model's instruction scheduling.

### 🔑 Q2: Do I need to enter the API Key every time I use it?

No. `x-cmd` will securely manage your configuration. After the first configuration is complete, you only need to enter `x claude mt` to directly enter working state.

### 💪 Q3: Is GLM-4.7's programming capability really strong enough?

GLM-4.7 is a highly efficient programming model deeply optimized by Moore Threads in collaboration with Silicon Flow, ranking in the first tier of the Code Arena leaderboard. In actual testing, it has strong logical reasoning capabilities for long contexts. Combined with MTT S5000's full-precision computing power, both response speed and code quality are guaranteed.

### 🌐 Q4: What's the difference from other domestic model adapters (such as x claude kimi)?

Both provide excellent domestic model experiences, but with slightly different focuses:
- **x claude kimi**: Kimi Code model has more advantages in ultra-long context (2 million words) and Chinese document understanding, suitable for handling large-scale legacy code bases.
- **x claude mt**: Based on MTT S5000 domestic GPU computing power, GLM-4.7 performs excellently in code generation speed, with more competitive pricing, suitable for users pursuing cost-effectiveness and domestic alternatives.
