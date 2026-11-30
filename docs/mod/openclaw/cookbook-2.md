---
url: /mod/openclaw/cookbook-2.md
---

# Configuration 1: Start by connecting to a large language model and using the management page quickly

::: danger ⚠️ Security Warning
OpenClaw (formerly Clawdbot) and its Agent-related capabilities may carry inherent risks.<br>
To prevent Agents from running out of control or persisting unexpectedly, X-CMD provides a "fail-safe" tool: [`x gram`](https://x-cmd.com/mod/gram).

This tool acts as an "emergency brake" capable of the following:
- Forced Termination: Immediately kills all related Agent processes;
- Data Preservation: Archives the Agent's memory data;
- Deep Cleanup: Removes the original execution directory to eliminate the risk of auto-recovery.

Related Reading: [[0201] Do not run OpenClaw as root! X-CMD v0.7.15 released: Kill all running Agents with a single command](https://x-cmd.com/blog/260201)
:::

Configuration isn't difficult, it just requires some patience ~ To make the whole process more systematic and easier to understand, we've divided the configuration into two main sections:

1. To connect to the AI brain, you need to configure authentication for accessing large language models.
2. To receive information from social software, you need to configure login authentication for social software.

Our tutorial will first help you complete step 1, because once that's done, you can quickly send messages for testing in the terminal or web interface, achieving the first milestone, and then integrate social software.

Note that the relatively more complex second step is not strictly necessary -- if you own a server and use the management page directly to send messages.
<!--

## Configure openai, claude, gemini API KEY

```bash
x openclaw setup --openai <key>
x openclaw setup --gemini <key>
x openclaw setup --glm <key>
x openclaw setup --kimi <key>
``` -->

## Use the official wizard for configuration

```bash
x openclaw onboard
```

### 1. Select Configuration Mode

After launching, read and agree to the terms, and you will see two options:

*   **Quickstart**: Recommended option. Automatically guides you through core configuration, which can be modified later via `x openclaw configure`.
*   **Manual**: Suitable for advanced users to customize specific items.

Here we choose **Quickstart**.

### 2. Choose Your AI Model

Based on your API account status, select the corresponding provider (OpenAI, Gemini, Claude, Kimi, etc.) and the specific model type.

![Configure Model](/image/mod/openclaw.2_1.webp)

### 3. Skip Social Software Configuration (Optional)

The wizard will ask if you want to configure social software. To quickly get the process running, we can **skip** this step for now and prioritize getting the web interface working.

![Social Software Configuration](/image/mod/openclaw.6_5.webp)

### 4. Configure Skills and Hooks

During the wizard process, the system will ask if you want to configure preset "skills".

*   **Skill Installation**: You can directly confirm the installation. The wizard usually asks which package manager you want to use; if you have Node.js installed, select **npm**.
*   **Select Features**: You can choose your preferred skills based on their descriptions, or skip them directly (you can always install them later in a conversation).

![Configure Skills](/image/mod/openclaw.2_2.webp)

The wizard will finally ask if you want to enable the following three important plugins. It is recommended to enable all of them:

*   **`boot-md` (Boot Guide)**: Automatically loads a Markdown text every time the bot starts. You can write custom rules, preferences, or project background here.
*   **`command-logger` (Command Log)**: Records key operations you perform in the terminal. This is very useful for troubleshooting and reviewing later.
*   **`session-memory` (Session Memory)**: Saves chat states, allowing the bot to "remember" previous context after restarting.

## Start Gateway

After configuration, execute the following command to start the service:

```bash
x openclaw gateway
```

![Start Gateway](/image/mod/openclaw.2_3.webp)

If your system is Linux and systemd is not installed, you can execute the following command to start the service:

```bash
x openclaw start
```

Now, your first milestone has been achieved! Open your browser and visit: http://127.0.0.1:18789/chat. You can now start working with your AI assistant on the web page.

## Protect Your Server with SSL

If you are on a standalone server and own a domain, you can use certbot to sign an SSL certificate to protect your server.

```bash
# Install certbot
x env use certbot
certbot
```
