---
url: /mod/termux/cookbook-3.md
---

# Efficient Use of Termux API

[Termux:API](https://github.com/termux/termux-api) provides an interface for Termux to access Android system functionalities, enabling users to control certain device hardware capabilities via the command line, such as battery information, vibration, SMS, and Text-to-Speech (TTS). However, the native commands are somewhat fragmented, presenting a barrier to entry for users.

`x-cmd` encapsulates these functionalities, unifying them into the `m` command set. This makes related operations easier to invoke and remember, significantly enhancing user-friendliness, especially for new users.

## Use Cases

### 📊 `m info`: Retrieving Termux System Environment Information

This command displays comprehensive details including Android version, CPU architecture, application permissions, and package versions, offering an at-a-glance overview. It is ideal for diagnosis, debugging, and providing feedback.
```bash
m info
```
![info](/image/mod/termux_info.webp)

### 2. 🎙️ `m say`: Making the Terminal Speak

This command invokes the system's speech engine to read out specified content (requires device support for TTS).
```bash
m say "Hello, Termux user"
```
> This is suitable for voice reminders, prompt assistants, or even "talking" automation scripts. As long as the system supports speech (which most Android devices have pre-installed), it can vocalize!

### 💬 `m sms`: SMS Control from the Terminal

Without needing a third-party app, you can directly read and send SMS messages via the command line:

```bash
m sms ls                    # Read recent SMS messages
m sms send -n <phone> "Hello"   # Send an SMS message
```

By default, it reads the 100 most recent SMS messages, presenting them with clear structure and clean output. This is suitable for scenarios such as automatic backups, content monitoring, and test automation.
![sms](/image/mod/termux_sms.webp)

---

### 🔋 `m battery`: Managing Battery Status

View real-time battery status: `x-cmd` displays current battery percentage, charging status, health condition, voltage, and other information in a structured format.

```bash
m battery
```

This is applicable for remote monitoring, low-battery detection, and script triggering scenarios. For example, you could write a script to send a notification or automatically execute a command when the battery level drops below 15%.
![battery](/image/mod/termux_battery.webp)

---

### 🌐 `m open` / `m br`: Opening Webpages and Files from the Terminal

To open local files or online links:
```bash
m open https://x-cmd.com
m open ./mydoc.pdf
```

For focused web navigation:
```bash
m br baidu.com
```

### 📳 `m vibrate`: Controlling Phone Vibration

This command makes the phone vibrate for a specified duration (in milliseconds), with a default of 200ms.
```bash
m vibrate              # Vibrates for 200ms by default
m vibrate 1000         # Vibrates for 1 second
m vibrate -f 3000      # Forces vibration for 3 seconds (even if silent)
```

## How to Install Termux:API

Optimal Installation Process:

1. **First, install the Termux:API application.** (The Termux official recommendation is to download it from the F-Droid app store, or via the [Termux:API plugin releases](https://github.com/termux/termux-api/releases)).
2. **Next, install the main Termux application.** (The Termux official recommendation is to download it from the F-Droid app store, or via the [Termux main app releases](https://github.com/termux/termux-app/releases)).
3. Launch **Termux:API** and **Termux App** in that specific order.
4. Within the Termux terminal, install `termux-api` using `termux pkg`:
```bash
pkg update
pkg install termux-api
```

**Important Notes:**
1. **Permission Management**
   The Termux application will request relevant permissions as required by its functionalities. Please grant them as needed.
2. **Background Operation Requirements**
   - Both the **Termux:API** and the main **Termux** application must be kept running in the background simultaneously.
   - **Explanation of Operation Mechanism**:
     - The main Termux application (Client) interacts with Termux:API (Server) via the `termux-api` toolkit.
     - Termux:API functions as the server, providing system-level feature support.
   - **Crucial Requirement**: When utilizing `termux-api` functionalities, it is essential to ensure that the Termux:API application remains active.
> 📌 **Tip**: Some Android systems may impose restrictions on background services.

## Conclusion: More Efficiently Invoking Termux and Android Functionalities

While Termux inherently possesses interfaces for accessing Android system capabilities, their usage can be somewhat fragmented. Through the `m` command encapsulation provided by `x-cmd`, users can quickly invoke functionalities such as speech, SMS, battery status, and vibration without needing to memorize complex commands.

This tool is well-suited for developers or terminal users who wish to leverage Termux for automation scripts, system monitoring, data notifications, and similar scenarios, significantly enhancing practical usability and operational efficiency.
