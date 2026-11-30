---
url: /de/mod/bwh/snapshot.md
---
# x bwh snapshot

Verwalten Sie Snapshots Ihrer VPS.

## Beispiele

Listet alle verfügbaren Snapshots der aktuellen VPS auf.

```sh
x bwh snapshot list
```

Erstellt einen neuen Snapshot mit der angegebenen Beschreibung.

```sh
x bwh snapshot create <description>
```

Löscht den angegebenen Snapshot.

```sh
x bwh snapshot delete <fileName>
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x bwh snapshot create](#x-bwh-snapshot-create) | Einen Snapshot erstellen. |
| [x bwh snapshot list](#x-bwh-snapshot-list) | Liste der Snapshots abrufen. |
| [x bwh snapshot delete](#x-bwh-snapshot-delete) | Snapshot anhand des Dateinamens löschen. |
| [x bwh snapshot restore](#x-bwh-snapshot-restore) | Snapshot anhand des Dateinamens wiederherstellen. |
| [x bwh snapshot sticky](#x-bwh-snapshot-sticky) | Sticky-Attribut setzen oder entfernen. |
| [x bwh snapshot sticky-disable](#x-bwh-snapshot-sticky-disable) | Deaktiviert die Möglichkeit, Sticky-Eigenschaften zu setzen oder zu entfernen |
| [x bwh snapshot export](#x-bwh-snapshot-export) | Erzeugt ein Token, mit dem der Snapshot an eine andere Instanz übertragen werden kann. |
| [x bwh snapshot import](#x-bwh-snapshot-import) | Importiert einen Snapshot aus einer anderen Instanz, die über VEID und Token identifiziert wird. |


### x bwh snapshot create

Einen Snapshot erstellen.


- **Verwendung**:

```sh
x bwh snapshot create
```

### x bwh snapshot list

Liste der Snapshots abrufen.


- **Verwendung**:

```sh
x bwh snapshot list
```

### x bwh snapshot delete

Snapshot anhand des Dateinamens löschen.


- **Verwendung**:

```sh
x bwh snapshot delete
```

### x bwh snapshot restore

Snapshot anhand des Dateinamens wiederherstellen.


- **Verwendung**:

```sh
x bwh snapshot restore
```

### x bwh snapshot sticky

Sticky-Attribut setzen oder entfernen.


- **Verwendung**:

```sh
x bwh snapshot sticky
```

### x bwh snapshot sticky-disable

Deaktiviert die Möglichkeit, Sticky-Eigenschaften zu setzen oder zu entfernen


- **Verwendung**:

```sh
x bwh snapshot sticky-disable
```

### x bwh snapshot export

Erzeugt ein Token, mit dem der Snapshot an eine andere Instanz übertragen werden kann.


- **Verwendung**:

```sh
x bwh snapshot export
```

### x bwh snapshot import

Importiert einen Snapshot aus einer anderen Instanz, die über VEID und Token identifiziert wird.


- **Verwendung**:

```sh
x bwh snapshot import
```