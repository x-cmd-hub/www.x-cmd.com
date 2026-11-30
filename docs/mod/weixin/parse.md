---
url: /mod/weixin/parse.md
---
# x weixin parse

Parse WeChat messages, automatically download and decrypt media files

## Examples

Parse message records from line 1 to 10

```sh
x weixin parse 1:10
```

Parse message records starting from line 5

```sh
x weixin parse 5
```

## Usage

```sh
x weixin parse <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Message line range, format as start:end or start |
