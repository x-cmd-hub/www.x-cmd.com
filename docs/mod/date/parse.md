---
url: /mod/date/parse.md
---
# x date parse

Parse a formatted time string into an epoch timestamp (default fmt='%Y-%m-%dT%H:%M:%S%z', falls back to system TZ when no offset is given)

## Usage

```sh
x date parse <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | Time string (required) |
| `#2` | Custom fmt format, optional; supports %Y %y %m %d %H %M %S %z %:z %% |
