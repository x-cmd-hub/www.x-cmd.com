---
url: /de/mod/dbnomics/series.md
---
# x dbnomics series

Zeitreihen abfragen

## Beispiele

Beispiel: Alle Serien im Datensatz ECB/CIS auflisten

```sh
x dbnomics series ECB CIS
```

Beispiel: Beobachtungen einschließen

```sh
x dbnomics series --observations ECB CIS
```

Beispiel: Beobachtungen für eine bestimmte Serie abrufen

```sh
x dbnomics series --observations ECB CIS A.S0.N.F_CEC_CGG_D0.F
```

## Verwendung

```sh
x dbnomics series [FLAGS] <#1> <#2> <#3>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Anbietercode |
| `#2` | Dataset-Code |
| `#3` | Seriencode (optional) |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--observations` | Beobachtungen zurückgeben |
| `--facets` | Dimensionsfacetten zurückgeben |
| `--no-metadata` | Keine Metadaten zurückgeben |
| `--format` | Ausgabeformat (json, csv) |
| `--align-periods` | Perioden über alle Serien hinweg ausrichten |
| `--dimensions` | JSON-Filterobjekt für Dimensionen |
| `--q` | Volltextsuchabfrage |
| `--limit` | Anzahl der zurückzugebenden Einträge (max. 1000) |
| `--offset` | Anzahl der zu überspringenden Einträge |
