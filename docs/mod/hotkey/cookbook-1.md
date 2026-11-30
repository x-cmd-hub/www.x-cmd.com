---
url: /mod/hotkey/cookbook-1.md
---

# Can't Write Commands? Press Ctrl+X to Let AI Help

Ever find yourself in these situations when typing commands in the terminal:

- Command arguments are too complex to remember?
- Typo causing pages of errors and you don't know what's wrong?
- Spent half an hour searching Google but still unsure about the correct syntax?

**Press Ctrl+X and let AI help!** This is the terminal AI assistant feature from x-cmd. Just press a shortcut key, describe what you need, and AI gives you the correct command.

## Quick Start

```bash
# Configure AI assistant
x hotkey co init

# Bind AI assistant to Ctrl+X shortcut
x hotkey use co
```

Once enabled, **press Ctrl+X anytime you encounter a command error or don't know how to write one**.

## Use Cases

### Scenario 1: Can't Write a Command

You want to delete files modified three days ago, but can't remember the `find` command parameters. Press **Ctrl+X** to summon the AI assistant, then enter your request:

```
🤖: I want to delete files modified three days ago
```

AI immediately gives you the correct command:

```bash
find . -mtime +3 -type f -exec rm {} \;
```

### Scenario 2: Can't Understand Error Messages

You run a `docker` command and get pages of English errors, feeling overwhelmed:

```
$ docker run nginx
docker: Error response from daemon: driver failed programming external connectivity on endpoint web:
Error starting userland proxy: listen tcp4 0.0.0.0:80: bind: address already in use.
```

Press **Ctrl+X** to summon AI and paste the error message:

```
🤖: What does this error mean? How do I fix it?
```

AI immediately analyzes the cause and provides a solution:

```
Port 80 is occupied. Stop the process using it, or use a different port:
docker run -p 8080:80 nginx
```

**No more copying error messages to search on Google!**

### Scenario 3: Cross-Platform Commands

You use macOS at work and a Linux server at home—some command parameters differ:

```
$ tar -I pigz -cf archive.tar.gz folder/
tar: unrecognized option '-I'
```

Press **Ctrl+X** to summon AI and describe your problem:

```
🤖: Why doesn't this command work on macOS?
```

AI knows you're on macOS and provides a compatible alternative:

```
macOS doesn't have pigz. Use the built-in gzip instead:
tar -czvf archive.tar.gz folder/
```

## vs. Browser Search

| Scenario | Browser Search | Press Ctrl+X |
|----------|---------------|--------------|
| Look up command syntax | Search "linux delete files modified 3 days ago", scroll through n results, compare which is correct | Describe your need, AI gives you the answer directly |
| Fix errors | Copy error → paste to search → find blog → compare solutions | Paste error to AI → get solution instantly |
| Check parameter usage | Search "tar command parameters" → read long man pages | Ask AI → simple Chinese explanation |

**Efficiency Gains:**

- No window switching (browser ↔ terminal)
- No ads or spam to scroll through
- AI knows your system, providing more accurate answers

## FAQ

### Q: Pressing Ctrl+X does nothing?

- First run `x hotkey use co` to enable the feature
- Bash 3.x requires pressing Ctrl+X twice; Bash 4.x/Zsh only needs once
- Make sure you're using Bash or Zsh

### Q: Do I need to configure an API key?

Yes. On first use, you'll be guided to configure an AI provider (OpenAI, Claude, etc.) API key.

### Q: Which AI providers are supported?

Supports major AI services: OpenAI, Claude, DeepSeek, Gemini, Tongyi Qianwen, and more.
