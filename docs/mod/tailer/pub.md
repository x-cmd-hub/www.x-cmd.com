---
url: /mod/tailer/pub.md
---
# x tailer pub

Publish message to all subscribers

## Examples

Example: Publish message to all subscribers

```sh
x tailer pub /tmp/subscriptions "hello world"
```

Example: Publish only to one-time subscribers

```sh
x tailer pub --once /tmp/subscriptions "hello world"
```

## Usage

```sh
x tailer pub [FLAGS] <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Subscribe directory path |
| `#2` | Message to publish (must not contain newlines) |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--once` | Publish only to one-time subscribers |
