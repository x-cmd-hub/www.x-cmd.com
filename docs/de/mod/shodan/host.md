---
url: /de/mod/shodan/host.md
---
# x shodan host

View and search domain information

## Beispiele

Shodan verwenden, um some Daten zu Apple herunterzuladen. (Standard ist die Datei x_shodan_data.json.)

```sh
x shodan download --limit 10 apple
```

Port-Informationen aus den heruntergeladenen Daten extrahieren und die Ergebnisse im CSV-Format ausgeben.

```sh
x shodan host csv -f x_shodan_data.json port
```

Informationen zum angegebenen Host (8.8.8.8) mit dem Shodan-Werkzeug auflisten

```sh
x shodan host ls 8.8.8.8
```

Shodan verwenden, um nach baidu.com zu suchen und die Ergebnisse nach dem Facet (der Dimension) "80" zu filtern

```sh
x shodan search --facet 80 baidu.com
```

Gibt die Gesamtzahl der Ergebnisse zurück

```sh
x shodan host count google.com
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x shodan host ls](#x-shodan-host-ls) | Interaktive Benutzeroberfläche zum Anzeigen von Informationen |
| [x shodan host ll](#x-shodan-host-ll) | Terminaltabelle zum Anzeigen von Informationen |
| [x shodan host csv](#x-shodan-host-csv) | JSON-Daten in das CSV-Format konvertieren und relevante Informationen extrahieren |
| [x shodan host count](#x-shodan-host-count) | Gibt die Gesamtzahl der Ergebnisse zurück |
| [x shodan host search](#x-shodan-host-search) | Host in Shodan suchen |
| [x shodan host download](#x-shodan-host-download) | Suchergebnisse herunterladen und in einer JSON-Datei speichern |


### x shodan host ls

Interaktive Benutzeroberfläche zum Anzeigen von Informationen


- **Verwendung**:

```sh
x shodan host ls
```

### x shodan host ll

Terminaltabelle zum Anzeigen von Informationen


- **Verwendung**:

```sh
x shodan host ll
```

### x shodan host csv

JSON-Daten in das CSV-Format konvertieren und relevante Informationen extrahieren


- **Verwendung**:

```sh
x shodan host csv [OPTIONS]
```

- **Optionen**:


| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `-f`, `--filename` |  | Pfad der JSON-Datei oder Pfad der komprimierten Datei |


### x shodan host count

Gibt die Gesamtzahl der Ergebnisse zurück


- **Verwendung**:

```sh
x shodan host count
```

### x shodan host search

Host in Shodan suchen


- **Verwendung**:

```sh
x shodan host search [FLAGS] [SUB_COMMAND] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Shodan-Suchanfrage |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--facet` | Eine durch Kommas getrennte Liste von Eigenschaften, für die Zusammenfassungsinformationen abgerufen werden |


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x shodan host search facet](#x-shodan-host-search-facet) | Alle Suchfacetten auflisten |
| [x shodan host search filter](#x-shodan-host-search-filter) | Alle während der Suche verfügbaren Filteroptionen auflisten |


### x shodan host search facet

Alle Suchfacetten auflisten


- **Verwendung**:

```sh
x shodan host search facet
```

### x shodan host search filter

Alle während der Suche verfügbaren Filteroptionen auflisten


- **Verwendung**:

```sh
x shodan host search filter
```

### x shodan host download

Suchergebnisse herunterladen und in einer JSON-Datei speichern


- **Verwendung**:

```sh
x shodan host download [FLAGS] <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Suchanfrage |


- **Flags**:


| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--limit` | Maximale Anzahl der herunterzuladenden Einträge. |
| `--all` | Alle herunterladen |
| `--file` | Dateiname |
