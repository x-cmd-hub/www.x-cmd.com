---
url: /mod/qywx/listen.md
---
# x qywx listen

Listen for WXwork messages via WebSocket long connection

## Examples

Start listening (output to stdout)

```sh
x qywx listen
```

Output messages in JSON format

```sh
x qywx listen --json
```

Start listening and save messages to file

```sh
x qywx listen --fp
```

## Usage

```sh
x qywx listen [FLAGS]
```

## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--fp` | Save received messages to data file |
| `--json` | Output in JSON format |
