---
url: /mod/dingtalk.md
---
# x dingtalk

Use x dingtalk send messages to your Dingtalk group. The first use requires configuring webhook url.


::: tip Instructions for get the webhook url for Dingtalk group bot:  https://open.dingtalk.com/document/orgapp/custom-robot-access#title-jfe-yo9-jl2
- Interactive env use `x dingtalk init` to initialize configuration. The configure will be saved locally.
- Run command `x dingtalk --cfg webhook=<webhook_url>` to add webhook url.
:::


## Examples

set webhook url

```sh
x dingtalk --cfg webhook=<webhook>
```

Send text type messages to Dingtalk group

```sh
x dingtalk send --text "x-cmd 新版本发布成功"
```

Send markdown type messages to your Dingtalk group

```sh
x dingtalk send --markdown --title "A Test" "## x-cmd 新版本发布成功\n v1.0.0"
```

A message with the title "Demo of Dingtalk" will be sent, linking to "https://x-cmd.com/mod/dingtalk"

```sh
x dingtalk send --richtext --card "Demo of Dingtalk" "https://x-cmd.com/mod/dingtalk" 'https://www.x-cmd.com/data-image/mod/ps.webp'

```

## Usage

```sh
x dingtalk [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--cfg` |  | manage configuration for Dingtalk |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--cur` | current session default value management |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x dingtalk send](/mod/dingtalk/send.md) | Send messages using a Dingtalk group bot (equivalent to `x dingtalk bot send`) |
| [x dingtalk bot](/mod/dingtalk/bot.md) | Send messages using a Dingtalk group bot |
| [x dingtalk init](/mod/dingtalk/init.md) | Initialize the configuration using interactive mode |
