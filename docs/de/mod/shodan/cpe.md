---
url: /de/mod/shodan/cpe.md
---
# x shodan cpe

Ein CPE 2.3-Wörterbuch basierend auf einem angegebenen Produkt abrufen

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x shodan cpe search](#x-shodan-cpe-search) | Ein CPE-2.3-Wörterbuch für ein angegebenes Produkt abrufen |
| [x shodan cpe count](#x-shodan-cpe-count) | Anzahl der berechtigten Einträge anzeigen |


### x shodan cpe search

Ein CPE-2.3-Wörterbuch für ein angegebenes Produkt abrufen


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x shodan cpe search --product](#x-shodan-cpe-search-product) | Der Produktname für die CVE-Informationsabfrage. |
| [x shodan cpe search --skip](#x-shodan-cpe-search-skip) | Anzahl der in der Ergebnismenge zu überspringenden CVEs. (Standardwert ist 0) |
| [x shodan cpe search --limit](#x-shodan-cpe-search-limit) | Die maximale Anzahl von CVEs, die in einer einzelnen Abfrage zurückgegeben werden (Standardwert ist 1000) |


### x shodan cpe search --product

Der Produktname für die CVE-Informationsabfrage.


- **Verwendung**:

```sh
x shodan cpe search --product <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Produktname |


### x shodan cpe search --skip

Anzahl der in der Ergebnismenge zu überspringenden CVEs. (Standardwert ist 0)


- **Verwendung**:

```sh
x shodan cpe search --skip <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Zahl |


### x shodan cpe search --limit

Die maximale Anzahl von CVEs, die in einer einzelnen Abfrage zurückgegeben werden (Standardwert ist 1000)


- **Verwendung**:

```sh
x shodan cpe search --limit <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Zahl |


### x shodan cpe count

Anzahl der berechtigten Einträge anzeigen


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x shodan cpe count --product](#x-shodan-cpe-count-product) | Der Produktname für die CVE-Informationsabfrage. |


### x shodan cpe count --product

Der Produktname für die CVE-Informationsabfrage.


- **Verwendung**:

```sh
x shodan cpe count --product <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Produktname |
