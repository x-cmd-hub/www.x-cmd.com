---
url: /de/mod/bwh/backup.md
---
# x bwh backup

Verwalten Sie Backups Ihrer VPS.

## Beispiele

Listet alle verfügbaren Backups der aktuellen VPS auf.

```sh
x bwh backup list
```

Kopiert das durch `<backupToken>` identifizierte Backup in einen Snapshot.

```sh
x bwh backup copytosnapshot <backupToken>
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x bwh backup list](#x-bwh-backup-list) | Liste der automatischen Backups abrufen. |
| [x bwh backup copytosnapshot](#x-bwh-backup-copytosnapshot) | Kopiert das durch Backuptoken identifizierte Backup in einen wiederherstellbaren Snapshot. |


### x bwh backup list

Liste der automatischen Backups abrufen.


- **Verwendung**:

```sh
x bwh backup list
```

### x bwh backup copytosnapshot

Kopiert das durch Backuptoken identifizierte Backup in einen wiederherstellbaren Snapshot.


- **Verwendung**:

```sh
x bwh backup copytosnapshot
```