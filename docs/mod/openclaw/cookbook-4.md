---
url: /mod/openclaw/cookbook-4.md
---

# 🚀 Quick Start: Using OpenClaw on WhatsApp

::: danger ⚠️ Security Warning
OpenClaw (formerly Clawdbot) and its Agent-related capabilities may carry inherent risks.<br>
To prevent Agents from running out of control or persisting unexpectedly, X-CMD provides a "fail-safe" tool: [`x gram`](https://x-cmd.com/mod/gram).

This tool acts as an "emergency brake" capable of the following:
- Forced Termination: Immediately kills all related Agent processes;
- Data Preservation: Archives the Agent's memory data;
- Deep Cleanup: Removes the original execution directory to eliminate the risk of auto-recovery.

Related Reading: [[0201] Do not run OpenClaw as root! X-CMD v0.7.15 released: Kill all running Agents with a single command](https://x-cmd.com/blog/260201)
:::

Want an always-on AI assistant on WhatsApp? Whether it's helping you write code, translate documents, or just chat, **OpenClaw** (formerly Clawdbot) seamlessly integrates large model capabilities into your phone via the WhatsApp Web protocol.

This tutorial will guide you directly into practice, skipping the tedious theory.

## 🛠️ Step One: Install clawdbot/openclaw

To better use clawdbot/openclaw, we have created the openclaw module. Users can install and use it with a single command:

```bash
x openclaw --install
```

Note that this command, in addition to installing openclaw, will also install common command-line tools required to run openclaw, such as sending and receiving tools, etc. Additionally, if you are on macOS, it will also use brew to install macOS-specific tools.

> If you don't have brew, you can run `x i brew` to quickly install brew.

---

## Configure using the official wizard

```bash
x openclaw onboard
```

### 1. Select Configuration Mode

After launching, read and agree to the terms, and you will see two options:

*   **Quickstart**: Recommended option. Automatically guides you through core configuration, which can be modified later via `x openclaw configure`.
*   **Manual**: Suitable for advanced users to customize details.

Here we choose **Quickstart**.

### 2. Choose Your AI Model

Based on your API account status, select the corresponding provider (OpenAI, Gemini, Claude, Kimi, etc.) and specific model version.

![Configure Model](/image/mod/openclaw.2_1.webp)

### 3. Connect WhatsApp (Scan QR Code to Log In)

After selecting WhatsApp in this step, the terminal will display a QR code. Open WhatsApp on your phone -> **Settings** -> **Linked Devices** -> **Link a Device**, and scan the QR code in the terminal.
After successful scanning, the terminal will prompt `WhatsApp logged in`.

![Configure Model](/image/mod/openclaw.5_2.webp)

### 4. Configure Skills and Hooks

During the wizard process, the system will ask whether to configure preset "skills".

*   **Skill Installation**: You can directly confirm the installation. The wizard usually asks which package manager you want to use; if you have Node.js installed, select **npm**.
*   **Select Features**: You can choose your preferred skills based on their descriptions, or skip them (you can always install them later in a conversation).

![Configure Skills](/image/mod/openclaw.2_2.webp)

Finally, the wizard will ask whether to enable the following three important plugins; it is recommended to enable all of them:

*   **`boot-md` (Boot Guide)**: Automatically loads a Markdown text every time the bot starts. You can write custom rules, preferences, or project background here.
*   **`command-logger` (Command Log)**: Records key operations you perform in the terminal. This is very useful for troubleshooting and reviewing later.
*   **`session-memory` (Session Memory)**: Saves chat state, allowing the bot to "remember" previous context after restarting.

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

Once started, you can chat with your AI assistant on WhatsApp.

![Connect test](/image/mod/openclaw.4_1.webp)

---

## ❓ Frequently Asked Questions (FAQ)

| Question | Solution |
| :------- | :------- |
| **QR code displays garbled characters?** | Try enlarging the terminal window, or switch to a UTF-8 compatible terminal (e.g., iTerm2, VS Code Terminal). |
| **Frequent disconnections?** | Ensure the device running OpenClaw does not enter sleep mode and has a stable network connection. |
| **Bot doesn't reply?** | Check the `x openclaw serve` logs. If it's a group chat, by default you need to **@mention the bot** to trigger a reply. |
