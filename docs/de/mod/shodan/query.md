---
url: /de/mod/shodan/query.md
---
# x shodan query

Suchabfrage

## Beispiele

Verfügbare Suchabfragebedingungen auflisten

```sh
x shodan query ls
```

Die beliebtesten Tags auflisten

```sh
x shodan query tag
```

Nach Abfragen im Zusammenhang mit 80 suchen

```sh
x shodan query search 80
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x shodan query ls](#x-shodan-query-ls) | Verfügbare Suchabfragebedingungen auflisten |
| [x shodan query search](#x-shodan-query-search) | Das Verzeichnis gespeicherter Suchabfragen durchsuchen |
| [x shodan query tag](#x-shodan-query-tag) | Die beliebtesten Tags auflisten |


### x shodan query ls

Verfügbare Suchabfragebedingungen auflisten


- **Verwendung**:

```sh
x shodan query ls [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--json` | Rohdaten im JSON-Format ausgeben |
| `--csv` | Rohdaten im CSV-Format ausgeben |
| `--app` | Daten mit interaktiver Benutzeroberfläche anzeigen |


### x shodan query search

Das Verzeichnis gespeicherter Suchabfragen durchsuchen


- **Verwendung**:

```sh
x shodan query search [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--json` | Rohdaten im JSON-Format ausgeben |
| `--csv` | Rohdaten im CSV-Format ausgeben |
| `--app` | Daten mit interaktiver Benutzeroberfläche anzeigen |


### x shodan query tag

Die beliebtesten Tags auflisten


- **Verwendung**:

```sh
x shodan query tag [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--json` | Rohdaten im JSON-Format ausgeben |
| `--csv` | Rohdaten im CSV-Format ausgeben |
| `--app` | Daten mit interaktiver Benutzeroberfläche anzeigen |
