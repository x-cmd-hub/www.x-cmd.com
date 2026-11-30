---
url: /mod/feishu/listen.md
---
# x feishu listen

Long-polling listener for Feishu messages


::: tip There are two listening modes:
1. --admin — Private chat mode (default), listens to private chats between the bot creator and the bot
2. --group — Group chat mode, automatically fetches all group list and listens to each group if chat_id not provided
:::

::: tip There are two output modes:
1. --fp — Save received messages to data file (default path ~/.x-cmd-feishu/data_&lt;chat_id&gt;.tsv)
2. --json — Output messages in JSON format to stdout
:::


## Examples

Start long-polling listener for Feishu messages (private chat mode)

```sh
x feishu listen
```

Listen in private chat mode

```sh
x feishu listen --admin
```

Listen in group chat mode for all group messages

```sh
x feishu listen --group
```

Listen in group chat mode for messages in specified group

```sh
x feishu listen --group <chat_id>
```

Start listener and save messages to data file

```sh
x feishu listen --fp
```

Output messages in JSON format

```sh
x feishu listen --json
```

## Usage

```sh
x feishu listen [OPTIONS] [FLAGS]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--group` |  | Listen in group chat mode, automatically fetches all group list if chat_id not provided |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--admin` | Listen in private chat mode |
| `--fp` | Save received messages to data file |
| `--json` | Output messages in JSON format |
