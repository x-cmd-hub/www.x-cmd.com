---
url: /de/mod/dbnomics/dataset.md
---
# x dbnomics dataset

Datensätze abfragen

## Beispiele

Beispiel: Alle ECB-Datensätze auflisten

```sh
x dbnomics dataset ECB
```

Beispiel: Auf 20 Datensätze begrenzen

```sh
x dbnomics dataset --limit 20 ECB
```

Beispiel: Details zum Datensatz ECB/CIS abrufen

```sh
x dbnomics dataset ECB CIS
```

## Verwendung

```sh
x dbnomics dataset [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anbietercode |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--limit` | Anzahl der zurückzugebenden Einträge |
| `--offset` | Anzahl der zu überspringenden Einträge |
