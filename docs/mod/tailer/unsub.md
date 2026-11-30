---
url: /mod/tailer/unsub.md
---
# x tailer unsub

Unsubscribe a message queue

## Examples

Example: Unsubscribe mymq

```sh
x tailer unsub /tmp/subscriptions mymq
```

Example: Unsubscribe one-time mymq

```sh
x tailer unsub --once /tmp/subscriptions mymq
```

## Usage

```sh
x tailer unsub [FLAGS] <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Subscribe directory path |
| `#2` | Subscriber name |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--once` | Unsubscribe one-time subscription |
