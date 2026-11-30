---
url: /de/mod/bakman.md
---
# x bakman

Einfaches Tool zum Sichern und Wiederherstellen von Dateien.



Funktionen:
- Erstellt automatisch Backups mit Zeitstempel
- Unterstützt das Auflisten, Wiederherstellen und Bereinigen von Backups
- Backups werden mit der ursprünglichen Pfadstruktur gespeichert


::: tip Speicherort der Sicherungen: $___X_CMD_ROOT_DATA/bakman/
Zeitstempelformat: YYMMDD_HHMMSS
:::


## Beispiele

Beispiel: eine einzelne Datei sichern

```sh
x bakman backup /path/to/config.json
```

Beispiel: mehrere Konfigurationsdateien stapelweise sichern

```sh
x bakman backup ~/.bashrc ~/.zshrc ~/.profile
```

Beispiel: alle Sicherungen auflisten

```sh
x bakman list
```

Beispiel: alle Backup-Versionen einer Datei auflisten

```sh
x bakman list /path/to/config.json
```

Beispiel: auf die neueste Version wiederherstellen

```sh
x bakman restore /path/to/config.json
```

Beispiel: auf eine bestimmte Version wiederherstellen

```sh
x bakman restore /path/to/config.json 260319_075050
```

Beispiel: vollständigen Pfad der neuesten Sicherung anzeigen

```sh
x bakman latest /path/to/config.json
```

Beispiel: alte Sicherungen bereinigen, die 5 neuesten behalten (Standard)

```sh
x bakman clean /path/to/config.json
```

Beispiel: benutzerdefinierte Anzahl, die 10 neuesten behalten

```sh
x bakman clean /path/to/config.json 10
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x bakman backup](/de/mod/bakman/backup.md) | Zeitgestempelte Sicherung von Datei(en) erstellen |
| [x bakman restore](/de/mod/bakman/restore.md) | Datei aus Sicherung wiederherstellen |
| [x bakman list](/de/mod/bakman/list.md) | Sicherungsdateien auflisten |
| [x bakman clean](/de/mod/bakman/clean.md) | Alte Sicherungen bereinigen und die N neuesten behalten |
| [x bakman latest](/de/mod/bakman/latest.md) | Pfad der neuesten Sicherung für eine Datei anzeigen |
