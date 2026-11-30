---
url: /mod/discord.md
---
# x discord

Use x discord send messages to your Discord group. The first use requires configuring webhook url.


::: tip Instructions for get the webhook url for Discord group bot:  https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks
- Interactive env use `x discord init` to initialize configuration. The configure will be saved locally.
- Run command `x discord --cfg webhook=<webhook_url>` to add webhook url.
:::


## Examples

Send text type messages to your discord

```sh
x discord send <content>
```

## Usage

```sh
x discord [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--cfg` |  | manage configuration for Discord |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--cur` | current session default value management |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x discord send](/mod/discord/send.md) | Send messages |
| [x discord bot](/mod/discord/bot.md) | Send messages |
| [x discord init](/mod/discord/init.md) | Initialize the configuration using interactive mode |
