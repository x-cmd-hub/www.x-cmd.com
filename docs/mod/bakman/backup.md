---
url: /mod/bakman/backup.md
---
# x bakman backup

Create timestamped backup of file(s)

## Examples

Example: backup a single file

```sh
x bakman backup /path/to/config.json
```

Example: batch backup multiple config files

```sh
x bakman backup ~/.bashrc ~/.zshrc ~/.profile
```

## Usage

```sh
x bakman backup <#1>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | File path(s) to backup (multiple supported) |
