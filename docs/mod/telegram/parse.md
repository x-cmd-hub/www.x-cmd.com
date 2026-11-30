---
url: /mod/telegram/parse.md
---
# x telegram parse

Parse Telegram messages, automatically download media files

## Examples

Parse message records from line 1 to 10 for chat -967810017

```sh
x telegram parse -967810017 1:10
```

Parse message records starting from line 5 for chat -967810017

```sh
x telegram parse -967810017 5
```

## Usage

```sh
x telegram parse <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Telegram chat ID or channel ID |
| `#2` | Message line range, format as start:end or start |
