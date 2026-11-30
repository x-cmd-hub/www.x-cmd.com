---
url: /mod/telegram/listen.md
---
# x telegram listen

Long-poll for Telegram messages

## Examples

Start long-polling listener for Telegram messages

```sh
x telegram listen
```

Start listener and save messages to data file

```sh
x telegram listen --fp
```

Output messages in JSON format

```sh
x telegram listen --json
```

## Usage

```sh
x telegram listen [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--fp` | Save received messages to data file |
| `--json` | Output messages in JSON format |
| `--timeout` | Timeout in seconds |
| `--offset` | Starting offset |
