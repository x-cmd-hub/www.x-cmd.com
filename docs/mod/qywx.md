---
url: /mod/qywx.md
---
# x qywx

Send and listen to WXwork messages using x qywx.


::: tip Webhook Bot (x qywx bot)
Use case: One-way notifications to groups, e.g., CI/CD build notifications (GitHub Actions), server monitoring alerts

Setup: https://x-cmd.com/mod/qywx/cookbook-1
:::

::: tip Intelligent Bot (x qywx abot)
Use case: Send and receive messages via WebSocket background listener service

First-time setup requires bot_id and bot_secret (from WXwork Open Platform application creation)

Configuration command: x qywx --cfg bot_id=&lt;id&gt; bot_secret=&lt;secret&gt;
:::

::: tip Integrate with claw as private AI assistant:
1. Configure bot_id and bot_secret
2. Start WXwork background listener service: x qywx abot service start
3. Start x claw to integrate with WXwork: x claw start --qywx
:::


## Examples

Initialize configuration in interactive mode

```sh
x qywx init
```

Send text messages to WXwork group

```sh
x qywx send --text "x-cmd 新版本发布成功"
```

Send text messages using intelligent bot

```sh
x qywx abot send --text --chatid <chat_id> "Hello"
```

Start intelligent bot listener service

```sh
x qywx abot service start
```

Stop listener service

```sh
x qywx abot service stop
```

Start interactive REPL mode, executing messages as commands and returning output

```sh
x qywx react --runner repl
```

## Usage

```sh
x qywx [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--cfg` |  | manage configuration for Qywx |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--cur` | current session default value management |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x qywx send](/mod/qywx/send.md) | Send messages using WXwork group bot (equivalent to `x qywx bot send`) |
| [x qywx bot](/mod/qywx/bot.md) | Send messages using WXwork group bot |
| [x qywx abot](/mod/qywx/abot.md) | Send messages and manage listener service using WXwork intelligent bot |
| [x qywx react](/mod/qywx/react.md) | Listen for WXwork messages and reply automatically based on the specified mode |
| [x qywx listen](/mod/qywx/listen.md) | Listen for WXwork messages via WebSocket long connection |
| [x qywx init](/mod/qywx/init.md) | Initialize the configuration using interactive mode |
