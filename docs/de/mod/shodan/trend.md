---
url: /de/mod/shodan/trend.md
---
# x shodan trend

Shodan Trends bietet eine monatliche Aufschlüsselung der historischen Shodan-Ergebnisse

## Beispiele

Alle Filter auflisten, die bei der Suche verwendet werden können

```sh
x shodan trend filter
```

Eine Liste der Facetten zurückgeben, mit denen sich die Top-Werte einer Eigenschaft aufschlüsseln lassen.

```sh
x shodan trend facets
```

Anzahl der Suchen pro Monat mit den Suchkriterien Port 22

```sh
x shodan trend search port:22
```

Mit der Shodan-Trends-Suche die Nutzung von Nginx-Produkten in bestimmten Ländern suchen

```sh
x shodan trend search -- product:nginx country
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x shodan trend search](#x-shodan-trend-search) | Shodan Trends bietet eine monatliche Aufschlüsselung der Shodan-Historie |


### x shodan trend search

Shodan Trends bietet eine monatliche Aufschlüsselung der Shodan-Historie


- **Verwendung**:

```sh
x shodan trend search [OPTIONS] [SUB_COMMAND]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--` |  |  |


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x shodan trend search filter](#x-shodan-trend-search-filter) | Alle Filter auflisten, die bei der Suche verwendet werden können |
| [x shodan trend search facets](#x-shodan-trend-search-facets) | Eine Liste der Facetten zurückgeben, mit denen sich die Top-Werte einer Eigenschaft aufschlüsseln lassen. |


### x shodan trend search filter

Alle Filter auflisten, die bei der Suche verwendet werden können


- **Verwendung**:

```sh
x shodan trend search filter [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--json` | Roh-JSON-Daten ausgeben |


### x shodan trend search facets

Eine Liste der Facetten zurückgeben, mit denen sich die Top-Werte einer Eigenschaft aufschlüsseln lassen.


- **Verwendung**:

```sh
x shodan trend search facets [FLAGS]
```

- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--json` | Roh-JSON-Daten ausgeben |
