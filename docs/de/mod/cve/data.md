---
url: /de/mod/cve/data.md
---
# x cve data

Lokalen CVE-Cache verwalten; Pfad, Status und Basis-URL abfragen

## Beispiele

Cache-Speicherort, Mirror und Alter der Dateien je Jahr anzeigen

```sh
x cve data status
```

Manifest und alle Jahresdateien parallel aktualisieren

```sh
x cve data update
```

Das Wurzelverzeichnis des Caches ausgeben

```sh
x cve data root
```

Die Upstream-Basis-URL ausgeben, mit der der Fetcher kommuniziert

```sh
x cve data base
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x cve data status](#x-cve-data-status) | Cache-Verzeichnis, Mirror und Alter der Dateien je Jahr anzeigen (Standard-Unterbefehl) |
| [x cve data update](#x-cve-data-update) | Manifest und alle Jahresdateien aktualisieren (HTTP/2 parallel) |
| [x cve data root](#x-cve-data-root) | Den Pfad zum Cache-Wurzelverzeichnis auf der Festplatte ausgeben |
| [x cve data index](#x-cve-data-index) | Den Pfad zu index.tsv auf der Festplatte ausgeben |
| [x cve data year](#x-cve-data-year) | Den Pfad zu cve-YYYY.tsv für das angegebene Jahr auf der Festplatte ausgeben |
| [x cve data base](#x-cve-data-base) | Die Upstream-Basis-URL ausgeben (hängt von --tag / --ghproxy ab) |
| [x cve data ensure-index](#x-cve-data-ensure-index) | index.tsv herunterladen, wenn es fehlt oder veraltet ist (1 Tag TTL) |
| [x cve data ensure-year](#x-cve-data-ensure-year) | cve-YYYY.tsv herunterladen, wenn es fehlt oder veraltet ist (1 Tag für das laufende Jahr, 30 Tage für ältere Jahre) |
| [x cve data ensure-years](#x-cve-data-ensure-years) | Mehrere Jahre in einem curl-Aufruf gesammelt herunterladen (HTTP/2-Multiplexing) |
| [x cve data fetch](#x-cve-data-fetch) | Eine einzelne URL in eine Datei abrufen (Ausweichoption) |
| [x cve data fetch-parallel](#x-cve-data-fetch-parallel) | Mehrere URLs parallel abrufen (Ausweichoption) |


### x cve data status

Cache-Verzeichnis, Mirror und Alter der Dateien je Jahr anzeigen (Standard-Unterbefehl)


- **Verwendung**:

```sh
x cve data status
```

### x cve data update

Manifest und alle Jahresdateien aktualisieren (HTTP/2 parallel)


- **Verwendung**:

```sh
x cve data update|refresh
```

### x cve data root

Den Pfad zum Cache-Wurzelverzeichnis auf der Festplatte ausgeben


- **Verwendung**:

```sh
x cve data root
```

### x cve data index

Den Pfad zu index.tsv auf der Festplatte ausgeben


- **Verwendung**:

```sh
x cve data index
```

### x cve data year

Den Pfad zu cve-YYYY.tsv für das angegebene Jahr auf der Festplatte ausgeben


- **Verwendung**:

```sh
x cve data year <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | 4-stellige Jahreszahl, z. B. 2024 |


### x cve data base

Die Upstream-Basis-URL ausgeben (hängt von --tag / --ghproxy ab)


- **Verwendung**:

```sh
x cve data base
```

### x cve data ensure-index

index.tsv herunterladen, wenn es fehlt oder veraltet ist (1 Tag TTL)


- **Verwendung**:

```sh
x cve data ensure-index
```

### x cve data ensure-year

cve-YYYY.tsv herunterladen, wenn es fehlt oder veraltet ist (1 Tag für das laufende Jahr, 30 Tage für ältere Jahre)


- **Verwendung**:

```sh
x cve data ensure-year
```

### x cve data ensure-years

Mehrere Jahre in einem curl-Aufruf gesammelt herunterladen (HTTP/2-Multiplexing)


- **Verwendung**:

```sh
x cve data ensure-years
```

### x cve data fetch

Eine einzelne URL in eine Datei abrufen (Ausweichoption)


- **Verwendung**:

```sh
x cve data fetch
```

### x cve data fetch-parallel

Mehrere URLs parallel abrufen (Ausweichoption)


- **Verwendung**:

```sh
x cve data fetch-parallel
```