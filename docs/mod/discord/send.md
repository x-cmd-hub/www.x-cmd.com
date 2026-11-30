---
url: /mod/discord/send.md
---
# x discord send

Send messages

## Examples

Send text type messages to your discord

```sh
x discord send <content>
```

Upload local file to your discord

```sh
x discord send file <file_path>
```

## Usage

```sh
x discord send [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--text` |  | Send text type messages |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--file` | Send local file |
| `--card` | Send card type messages |


## Sub Commands

| Name | Description |
| ------- | ------- |
| [x discord send --raw](#x-discord-send-raw) | send raw json |


### x discord send --raw

send raw json


- **Examples**:

Send markdown type messages to Discord group

```sh
x discord send --raw - <<A
  {
      "msgtype": "markdown",
      "markdown": {
          "content": ""
      }
  }
  A

```

Reading JSON data from a file and sending a message

```sh
cat markdown.json | x discord send --raw -
```

- **Usage**:

```sh
x discord send --raw [FLAGS] <#1>
```

- **Arguments**:


| Argument | Description |
| ------- | ------- |
| `#1` | The original JSON message content that was sent. You can read JSON data from standard input using "-" |


- **Flags**:


| Name, Shorthand | Description |
| ------- | ------- |
| `--json`, `-j` | Output in Json format |
| `--webhook` | The webhook used by the specified group of bots to send messages |
