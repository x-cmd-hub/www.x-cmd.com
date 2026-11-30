---
url: /mod/bakman/restore.md
---
# x bakman restore

Restore file from backup

## Examples

Example: restore latest version

```sh
x bakman restore /path/to/config.json
```

Example: restore specific version

```sh
x bakman restore /path/to/config.json 260319_075050
```

## Usage

```sh
x bakman restore <#1> <#2>
```

## Arguments

| Argument | Description |
| ------- | ------- |
| `#1` | File path to restore |
| `#2` | Backup version timestamp (optional, defaults to latest) |
