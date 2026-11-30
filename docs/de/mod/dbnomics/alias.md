---
url: /de/mod/dbnomics/alias.md
---
# x dbnomics alias

Vordefinierte Alias-Tabelle für Indikatoren ansehen

## Beispiele

Beispiel: Alle vordefinierten Aliase auflisten

```sh
x dbnomics alias
```

Beispiel: Nach CPI-bezogenen Aliasen suchen

```sh
x dbnomics alias cpi
```

Beispiel: Ausgabe im CSV-Format, geeignet für Tabellenkalkulation oder Skripte

```sh
x dbnomics alias --csv
```

## Verwendung

```sh
x dbnomics alias [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Suchbegriff (optional) |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--csv` | Ausgabe im CSV-Format |
| `--tsv` | Ausgabe im TSV-Format |
| `--json` | Ausgabe im JSON-Format |
