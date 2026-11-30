---
url: /mod/openclaw/cookbook-7.md
---

## 🛠️ Quick Start: Build Your Private AI Assistant

::: danger ⚠️ Security Warning
OpenClaw (formerly Clawdbot) and its agent-related features may pose certain risks.<br>To prevent agents from going out of control or running continuously, X-CMD provides the "last resort" tool [`x gram`](https://x-cmd.com/mod/gram).

This tool can act as an "emergency brake" and perform the following operations:
- Forced Shutdown: Immediately terminate all related agent processes;
- Data Preservation: Archive the agent's memory data;
- Thorough Cleanup: Clear the original running directory, eliminating the risk of automatic recovery.

Related reading: [[0201] Do not use clawdbot openclaw on root! x-cmd releases 0.7.15, one command to kill all running Agents](https://x-cmd.com/blog/260201)
:::

### 🛠️ Install OpenClaw

Using x-cmd, you can install dependencies and Skill tools with a single command, simplifying the complex installation process into one step:

```sh
x openclaw --install
```

⚠️ Although OpenClaw is extremely powerful, its adaptation to the domestic ecosystem is not yet perfect, and it involves sensitive computer control permissions. **It is strongly recommended not to install it on personal computers containing important data.**

---

### Use Ollama to Drive OpenClaw

If you don't have Ollama, you can install it with `x ollama install`.

#### 1. Download a Local Model

For quick verification, we will use llama3.2:3b for this demonstration:

```bash
x ollama pull llama3.2:3b
```

Official recommendation: For better logical execution, it is recommended to use models with a large context window (64k tokens or more is suggested).

#### 2. One-click Configuration and Launch

A single command automatically completes the configuration and starts the gateway:

```bash
x ollama launch openclaw
```

![Using Ollama](/image/mod/openclaw.7_1.webp)

In the opened terminal interactive interface, confirm the model and press Tab to proceed to the next step:

- For initialized OpenClaw users: OpenClaw will directly call the selected local model to start the gateway. You can then visit `http://127.0.0.1:18789` in your browser to test if the deployment was successful.
- For first-time OpenClaw users: The system will detect missing configurations and automatically enter "Onboarding Wizard" mode to guide you through initialization. You can follow the steps below to complete the configuration.

### Configure OpenClaw (First-time Use)

If this is your first time running, please follow these steps to complete the core settings:

#### 1. Choose Configuration Mode

After reading and agreeing to the terms, we select "Quickstart":

*   **Quickstart**: Automatically guides you through core configuration, which can be modified later using the `configure` command.
*   **Manual**: Suitable for advanced users to customize detailed settings.

#### 2. Select Your AI Model

In the "Config handling" step, choose "Use existing values" to use the Ollama model specified in the `launch` command.

#### 3. Skip Social Software Configuration (Optional)

The wizard will ask if you want to configure social software. To quickly get the process running, we can **skip this step** for now and prioritize getting the web interface working.

![Social Software Configuration](/image/mod/openclaw.6_5.webp)

### 4. Configure Skills and Hooks

During the wizard process, the system will ask if you want to configure preset "skills".

*   **Skill Installation**: You can directly confirm the installation. The wizard usually asks which package manager you want to use; if you have Node.js installed, select **npm**.
*   **Select Features**: You can choose skills based on their descriptions, or simply skip them (you can always install them later in the conversation).

![Configure Skills](/image/mod/openclaw.2_2.webp)

Finally, the wizard will ask whether to enable the following three important plugins. It is recommended to enable all of them:

*   **`boot-md` (Bootstrapping)**: Automatically loads a Markdown text every time the bot starts. You can write custom rules, preferences, or project background here.
*   **`command-logger` (Command Log)**: Records key operations you perform in the terminal. This is very useful for troubleshooting and review later.
*   **`session-memory` (Session Memory)**: Saves chat states, allowing the bot to "remember" previous contexts after restarting.

After configuration, select **Web UI** and visit `http://127.0.0.1:18789` in your browser to test if the deployment was successful.

---

Local models ≠ omnipotent. In terms of "absolute intelligence," they may not yet catch up to cloud flagships, but in the three dimensions of **security, controllability, and low cost**, local models are superior.

When an AI Agent starts taking over your computer, **privacy and cost are definitely more important than model rankings.** Ollama + OpenClaw may not be the flashiest solution, but it is "reassuring for long-term use" option.
