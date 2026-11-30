---
url: /mod/feishu/parse.md
---
# x feishu parse

Parse Feishu messages, automatically download media files

## Examples

Parse message records from line 1 to 10 for chat oc_xxxxx

```sh
x feishu bot parse oc_xxxxx 1:10
```

Parse message records starting from line 5 for chat oc_xxxxx

```sh
x feishu bot parse oc_xxxxx 5
```

## Usage

```sh
x feishu parse <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Feishu chat ID or conversation ID |
| `#2` | Message line range, format as start:end or start |
