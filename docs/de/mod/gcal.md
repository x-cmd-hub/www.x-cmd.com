---
url: /de/mod/gcal.md
---
# x gcal

Dieses Erweiterungsmodul stellt eine Hülle um GNU gcal bereit, um die Konfiguration und die Anpassung des Verhaltens zu vereinfachen und die Funktionalität weiter auszubauen.

## Beispiele

Interaktive Konfiguration starten, um Ländercode und Kalenderformat festzulegen

```sh
x gcal --init
```

Den Kalender dieses Monats ausgeben.

```sh
x gcal
```

Einen Kalender für 2025 ausgeben.

```sh
x gcal 2025
```

Alle unterstützten Ländercodes für Feiertage auflisten

```sh
x gcal cc
```

Den Kalender so konfigurieren, dass er die chinesischen Feiertage verwendet

```sh
x gcal --cfg cc=CN
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gcal -hh](/de/mod/gcal/-hh.md) | Erweiterte Hilfe anzeigen und das Programm beenden |
| [x gcal -L](/de/mod/gcal/-L.md) | Softwarelizenz anzeigen und das Programm beenden |
| [x gcal -V](/de/mod/gcal/-V.md) | Versionsinformationen anzeigen und das Programm beenden |
| [x gcal -p](/de/mod/gcal/-p.md) | Ausgabe über den externen Pager `less` leiten |
| [x gcal init](/de/mod/gcal/init.md) | Konfiguration im interaktiven Modus initialisieren |
| [x gcal cfg](/de/mod/gcal/cfg.md) | Konfigurationsdateien und Einstellungen verwalten, etwa Ländercode und Kalendertyp |
| [x gcal cur](/de/mod/gcal/cur.md) | Verwaltung der Standardwerte der aktuellen Sitzung |
| [x gcal cc](/de/mod/gcal/cc.md) | Unterstützte Ländercodes für die Feiertagskonfiguration anzeigen |
| [x gcal --runmain](/de/mod/gcal/--runmain.md) | Den Befehl gcal direkt ausführen (zuerst wird das im System installierte gcal verwendet, andernfalls das von pixi exec bereitgestellte gcal). |
