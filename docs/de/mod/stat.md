---
url: /de/mod/stat.md
---
# x stat

Zeigt Informationen zum Status von Dateien oder Dateisystemen an.

Zeigt detaillierte Metadaten wie Berechtigungen, Eigentümer, Größe,

Zeitstempel und andere Dateiattribute.

## Beispiele

Beispiel: Details aller Dateien im aktuellen Pfad mit der TUI anzeigen

```sh
x stat
```

Beispiel: Den detaillierten Status von file.txt anzeigen

```sh
x stat file.txt
```

Beispiel: Den Dateisystemstatus des Stammverzeichnisses anzeigen

```sh
x stat -f /
```

Beispiel: Dateistatus im JSON-Format ausgeben

```sh
x stat -j file.txt
```

Beispiel: Interaktive Oberfläche starten, um den Dateistatus zu durchsuchen

```sh
x stat --app
```

## Verwendung

```sh
x stat <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Datei |
