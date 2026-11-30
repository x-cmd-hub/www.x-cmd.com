---
url: /mod/claude/cookbook-2.md
---

# Claude Code Connect to Zhipu GLM-5 Model Tutorial - x claude zhipu Configuration Guide

## 🤔 Why Choose `x claude zhipu`?

1.  **⚡ Simplified Configuration**: Say goodbye to tedious configuration, no need to read Claude Code documentation to figure out how to modify environment variables or Base URL.
2.  **🤝 Best of Both Worlds**: Retain Claude Code's excellent task orchestration and terminal execution capabilities while enjoying Zhipu AI's professional standards in code generation and bug fixing.
3.  **⚡ Quick Configuration**: The entire adaptation process takes less than 5 seconds.

## 🚀 Quick Start

You don't need to configure complex proxies or manually edit `config` files, just follow these steps:

### 1️⃣ Configure Zhipu AI API Key

After obtaining the [Zhipu AI API Key](https://open.bigmodel.cn/usercenter/proj-mgmt/apikeys), you don't need to manually modify complex configuration files. Simply use `x-cmd`'s interactive command to complete environment initialization.

```bash
# Configure zhipu API key
x zhipu init
```

- **Interactive Configuration**: The system will prompt you to enter the API Key you just obtained and set the AI model to use (such as glm-5).

- **Automatic Save**: x-cmd will automatically configure the key securely into global environment variables for subsequent calls by `x claude` and zhipu-related modules.

### 2️⃣ One Command Opens a New World

Enter directly in the terminal:

```bash
x claude zhipu
```

Once setup is complete, it will automatically complete all adaptation work for you (including dependency installation and environment configuration) and directly launch the familiar Claude Code interface.

### 3️⃣ Start Coding!

Now you can give it commands as usual:
*   "Help me refactor this Python function to improve code readability."
*   "Analyze the time complexity of this JavaScript code."
*   "Generate corresponding database table structure based on this requirements document."

You'll find that it not only has strong comprehension capabilities but also has clear thinking when handling complex logic, with high code quality.

## ❓ Frequently Asked Questions (FAQ)

### ❌ Q1: Will using x claude zhipu affect Claude Code's original functionality?

No. The essence of `x claude zhipu` is replacing the underlying inference engine (Model Backend). Claude Code's powerful Agent capabilities (such as reading files, executing test commands, searching code) are still retained, it just now follows Zhipu AI's instruction scheduling.

### 🔑 Q2: Do I need to enter the API Key every time I use it?

No. `x-cmd` will securely manage your configuration. After the first configuration is complete, you only need to enter `x claude zhipu` to directly enter working state.

### 💪 Q3: Is Zhipu AI's model really strong enough for handling code?

`x claude zhipu` connects to Zhipu AI's **latest released GLM-5 model**, which has been comprehensively optimized for code understanding, generation, and debugging.
