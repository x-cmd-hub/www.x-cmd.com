---
url: /mod/tailer/sub.md
---
# x tailer sub

Subscribe a message queue

## Examples

Example: Subscribe mymq queue

```sh
x tailer sub /tmp/subscriptions mymq /tmp/mq
```

Example: One-time subscribe mymq queue

```sh
x tailer sub --once /tmp/subscriptions mymq /tmp/mq
```

## Usage

```sh
x tailer sub [FLAGS] <#1> <#2> <#3>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Subscribe directory path |
| `#2` | Subscriber name |
| `#3` | Message queue folder path |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--once` | One-time subscription, automatically unsubscribed after publishing |
