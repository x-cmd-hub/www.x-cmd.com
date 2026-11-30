---
url: /mod/bakman.md
---
# x bakman

Simple file backup and restore tool.



Features:
- Automatically creates timestamped backups
- Support for listing, restoring, and cleaning backups
- Backups stored with original path structure


::: tip Backup location: $___X_CMD_ROOT_DATA/bakman/
Timestamp format: YYMMDD_HHMMSS
:::


## Examples

Example: backup a single file

```sh
x bakman backup /path/to/config.json
```

Example: batch backup multiple config files

```sh
x bakman backup ~/.bashrc ~/.zshrc ~/.profile
```

Example: list all backups

```sh
x bakman list
```

Example: list all backup versions for a file

```sh
x bakman list /path/to/config.json
```

Example: restore to latest version

```sh
x bakman restore /path/to/config.json
```

Example: restore to specific version

```sh
x bakman restore /path/to/config.json 260319_075050
```

Example: show full path of latest backup

```sh
x bakman latest /path/to/config.json
```

Example: clean old backups, keep 5 newest (default)

```sh
x bakman clean /path/to/config.json
```

Example: custom keep count, keep 10 newest

```sh
x bakman clean /path/to/config.json 10
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x bakman backup](/mod/bakman/backup.md) | Create timestamped backup of file(s) |
| [x bakman restore](/mod/bakman/restore.md) | Restore file from backup |
| [x bakman list](/mod/bakman/list.md) | List backup files |
| [x bakman clean](/mod/bakman/clean.md) | Clean old backups, keeping N newest |
| [x bakman latest](/mod/bakman/latest.md) | Show latest backup path for a file |
