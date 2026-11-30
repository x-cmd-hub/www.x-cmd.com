---
url: /de/mod/bakman/restore.md
---
# x bakman restore

Datei aus Sicherung wiederherstellen

## Beispiele

Beispiel: neueste Version wiederherstellen

```sh
x bakman restore /path/to/config.json
```

Beispiel: bestimmte Version wiederherstellen

```sh
x bakman restore /path/to/config.json 260319_075050
```

## Verwendung

```sh
x bakman restore <#1> <#2>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Wiederherzustellender Dateipfad |
| `#2` | Zeitstempel der Backup-Version (optional, Standard ist die neueste) |
