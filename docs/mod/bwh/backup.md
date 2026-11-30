---
url: /mod/bwh/backup.md
---
# x bwh backup

Manage backups of your VPS.

## Examples

Lists all available backups for the current VPS.

```sh
x bwh backup list
```

Copies the backup identified by `<backupToken>` to a snapshot.

```sh
x bwh backup copytosnapshot <backupToken>
```

## Sub Commands

| Name | Description |
| ------- | ------- |
| [x bwh backup list](#x-bwh-backup-list) | Get list of automatic backups. |
| [x bwh backup copytosnapshot](#x-bwh-backup-copytosnapshot) | Copies a backup identified by backupToken (returned by backup/list) into a restorable Snapshot. |


### x bwh backup list

Get list of automatic backups.


- **Usage**:

```sh
x bwh backup list
```

### x bwh backup copytosnapshot

Copies a backup identified by backupToken (returned by backup/list) into a restorable Snapshot.


- **Usage**:

```sh
x bwh backup copytosnapshot
```