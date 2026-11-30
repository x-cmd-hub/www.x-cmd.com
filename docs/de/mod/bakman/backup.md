---
url: /de/mod/bakman/backup.md
---
# x bakman backup

Zeitgestempelte Sicherung von Datei(en) erstellen

## Beispiele

Beispiel: eine einzelne Datei sichern

```sh
x bakman backup /path/to/config.json
```

Beispiel: mehrere Konfigurationsdateien stapelweise sichern

```sh
x bakman backup ~/.bashrc ~/.zshrc ~/.profile
```

## Verwendung

```sh
x bakman backup <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Zu sichernder Dateipfad (mehrere möglich) |
