---
url: /mod/tailer/run.md
---
# x tailer run

Start message queue listener, continuously read and process messages

## Usage

```sh
x tailer run [OPTIONS] <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Message queue folder path |


## Options

| Name, Shorthand | Default | Description |
| ------- | ------- | ------- |
| `--gc` |  | Garbage collection threshold, rotate queue file after processing this many messages |
