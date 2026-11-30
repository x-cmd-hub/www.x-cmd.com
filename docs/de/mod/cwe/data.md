---
url: /de/mod/cwe/data.md
---
# x cwe data

Lokalen CWE-Cache verwalten; Pfad, Status und Basis-URL abfragen

## Beispiele

Cache-Pfad, Spiegel und Alter des Katalogs anzeigen

```sh
x cwe data status
```

Den Katalog von MITRE erneut herunterladen

```sh
x cwe data update
```

Das Cache-Stammverzeichnis ausgeben

```sh
x cwe data root
```

Die Upstream-Basis-URL ausgeben, mit der der Fetcher kommuniziert

```sh
x cwe data base
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x cwe data status](#x-cwe-data-status) | Cache-Verzeichnis, Spiegel und Alter des Katalogs anzeigen (Standard-Unterbefehl) |
| [x cwe data update](#x-cwe-data-update) | Den Katalog von MITRE aktualisieren (erzwingt einen erneuten Download) |
| [x cwe data root](#x-cwe-data-root) | Den Pfad zum Cache-Stammverzeichnis auf der Festplatte ausgeben |
| [x cwe data csv](#x-cwe-data-csv) | Den Pfad der zwischengespeicherten 2000.csv auf der Festplatte ausgeben |
| [x cwe data zip](#x-cwe-data-zip) | Den Pfad der zwischengespeicherten 2000.csv.zip auf der Festplatte ausgeben |
| [x cwe data base](#x-cwe-data-base) | Die Upstream-Basis-URL ausgeben (hängt von --tag ab) |
| [x cwe data ensure](#x-cwe-data-ensure) | Den Katalog herunterladen, falls er fehlt oder veraltet ist (30-Tage-TTL) |
| [x cwe data fetch](#x-cwe-data-fetch) | Eine einzelne URL in eine Datei abrufen (Notausstieg) |


### x cwe data status

Cache-Verzeichnis, Spiegel und Alter des Katalogs anzeigen (Standard-Unterbefehl)


- **Verwendung**:

```sh
x cwe data status
```

### x cwe data update

Den Katalog von MITRE aktualisieren (erzwingt einen erneuten Download)


- **Verwendung**:

```sh
x cwe data update|refresh
```

### x cwe data root

Den Pfad zum Cache-Stammverzeichnis auf der Festplatte ausgeben


- **Verwendung**:

```sh
x cwe data root
```

### x cwe data csv

Den Pfad der zwischengespeicherten 2000.csv auf der Festplatte ausgeben


- **Verwendung**:

```sh
x cwe data csv
```

### x cwe data zip

Den Pfad der zwischengespeicherten 2000.csv.zip auf der Festplatte ausgeben


- **Verwendung**:

```sh
x cwe data zip
```

### x cwe data base

Die Upstream-Basis-URL ausgeben (hängt von --tag ab)


- **Verwendung**:

```sh
x cwe data base
```

### x cwe data ensure

Den Katalog herunterladen, falls er fehlt oder veraltet ist (30-Tage-TTL)


- **Verwendung**:

```sh
x cwe data ensure
```

### x cwe data fetch

Eine einzelne URL in eine Datei abrufen (Notausstieg)


- **Verwendung**:

```sh
x cwe data fetch
```