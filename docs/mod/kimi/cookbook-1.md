---
url: /mod/kimi/cookbook-1.md
---

# Faster Than Claude Code, Domestic AI Programming Assistant Kimi Code

Using Claude Code or Cursor with unstable connections and frequent timeouts?

Today, here's a better option accessible directly in China with stronger Chinese understanding and superior terminal operation — **Kimi CLI**.

## What is Kimi CLI?

Kimi CLI is a terminal AI programming agent launched by Moonshot AI.

| Feature | Claude Code | Cursor | Kimi CLI |
|---------|-------------|--------|----------|
| Network | VPN required | VPN required | **China-accessible** |
| Chinese | Average | Average | **Stronger** |
| Terminal | Limited | None | **Full control** |

## Installation

One command:

```sh
x kimi
```

Auto-installs on first run. To upgrade:

```sh
x kimi --upgrade
```

## Core Advantages

### 1. China-Accessible, No VPN Needed

Claude Code and Cursor both require stable VPN connections. Kimi CLI works directly in China with faster, more stable responses.

### 2. Stronger Chinese Understanding

As a domestic AI, Kimi understands Chinese instructions more accurately:

```
帮我写一个批量重命名图片的脚本，按拍摄日期重命名
```

It understands Chinese context like "拍摄日期" (shooting date) better than Claude.

### 3. True Terminal Native

Press `Ctrl-X` to switch to Shell command mode, and AI executes any terminal command for you:

```
帮我创建一个 React 项目并启动开发服务器
```

Kimi will sequentially execute `npx create-react-app`, `npm install`, `npm start` — all in one go.

### 4. ACP Protocol Support

Native Agent Client Protocol support, seamlessly integrated with Zed, JetBrains and other editors:

```json
{
  "agent_servers": {
    "Kimi Code CLI": {
      "command": "kimi",
      "args": ["acp"],
      "env": {}
    }
  }
}
```

## Comparison Experience

### Scenario: Fix Errors

**Cursor**: Open editor → Wait for indexing → Right-click AI Chat → Paste error → 30s+

**Kimi CLI**: "帮我看看这个报错 TypeError: Cannot read property 'map' of undefined", result in 3 seconds.

### Scenario: Write Scripts

Kimi has better understanding of Chinese instructions and can handle complex requirements.

## When to Use Kimi CLI

- Unstable connections, slow responses
- Many Chinese instruction understanding needs
- Pure terminal operation scenarios
- Want faster response speed

## Summary

- Install: `x kimi`
- Upgrade: `x kimi --upgrade`
- Website: https://github.com/MoonshotAI/kimi-cli

Found it useful? Like and share～
