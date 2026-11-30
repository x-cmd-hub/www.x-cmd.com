---
url: /mod/bakman/clean.md
---
# x bakman clean

Clean old backups, keeping N newest

## Examples

Example: keep 5 newest backups (default)

```sh
x bakman clean /path/to/config.json
```

Example: custom keep 10 newest backups

```sh
x bakman clean /path/to/config.json 10
```

## Usage

```sh
x bakman clean <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | File path to clean backups for |
| `#2` | Number of backups to keep (default: 5) |
