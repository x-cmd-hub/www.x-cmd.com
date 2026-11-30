---
url: /mod/tailer/sublist.md
---
# x tailer sublist

List all subscribers

## Examples

Example: List all subscribers

```sh
x tailer sublist /tmp/subscriptions
```

Example: List one-time subscribers only

```sh
x tailer sublist --once /tmp/subscriptions
```

Example: List permanent subscribers only

```sh
x tailer sublist --always /tmp/subscriptions
```

## Usage

```sh
x tailer sublist [FLAGS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Subscribe directory path |


## Flags

| Name, Shorthand | Description |
| ------- | ------- |
| `--once` | Show only one-time subscribers |
| `--always` | Show only permanent subscribers |
