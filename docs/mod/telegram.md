---
url: /mod/telegram.md
---
# x telegram

Use x telegram send messages to your Telegram group or channel. The first use requires configuring bot token.


::: tip Group Bot (x telegram bot)
Use case: One-way notifications to groups/channels, e.g., CI/CD build notifications, server monitoring alerts

First-time setup requires bot token

Configuration command: x telegram --cfg token=&lt;token&gt;

Setup guide: https://core.telegram.org/bots#how-do-i-create-a-bot
:::

::: tip Integrate with x claw as private AI assistant:
1. Configure bot token
2. Start Telegram gateway service: x telegram bot service start
3. Start x claw with Telegram: x claw start --telegram
:::


## Examples

Initialize configuration in interactive mode

```sh
x telegram init
```

Set the group bot's token

```sh
x telegram --cfg token=<token>
```

Send text type messages to Telegram group

```sh
x telegram send --text "x-cmd v1.0 released successfully"
```

Send text type messages to Telegram channel

```sh
x telegram send --text --chatid "@channelusername" "x-cmd v1.0 released successfully"
```

Send a.png images to Telegram group

```sh
x telegram send --image --chatid "-967810017" --file_path ./a.png
```

Start Telegram gateway service

```sh
x telegram bot service start
```

Show gateway service status

```sh
x telegram bot service status
```

Show gateway service log

```sh
x telegram bot service log
```

Stop gateway service

```sh
x telegram bot service stop
```

## Usage

```sh
x telegram [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--cfg` |  | manage configuration for telegram |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--cur` | current session default value management |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x telegram send](/mod/telegram/send.md) | Send messages using a Telegram group bot (equivalent to `x telegram bot send`) |
| [x telegram bot](/mod/telegram/bot.md) | Send messages using a Telegram group bot |
| [x telegram listen](/mod/telegram/listen.md) | Long-poll for Telegram messages |
| [x telegram parse](/mod/telegram/parse.md) | Parse Telegram messages, automatically download media files |
| [x telegram init](/mod/telegram/init.md) | Initialize the configuration using interactive mode |
| [x telegram react](/mod/telegram/react.md) | Listen for Telegram messages and reply automatically based on the specified mode |
