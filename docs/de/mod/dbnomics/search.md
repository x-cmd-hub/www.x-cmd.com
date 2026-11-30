---
url: /de/mod/dbnomics/search.md
---
# x dbnomics search

Volltextsuche in Datensätzen


::: tip
Suchergebnisse sind oft ungenau. Nutze besser den Pfad provider → dataset → series, um Daten zu finden.
:::


## Beispiele

Beispiel: Nach GDP France suchen

```sh
x dbnomics search "GDP France"
```

Beispiel: Suchergebnisse als JSON ausgeben, zur programmatischen Nutzung

```sh
x dbnomics search --json "unemployment"
```

## Verwendung

```sh
x dbnomics search [FLAGS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Suchbegriff |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--limit` | Anzahl der zurückzugebenden Einträge (max. 100) |
| `--offset` | Anzahl der zu überspringenden Einträge |
