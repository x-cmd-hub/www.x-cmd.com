---
url: /de/mod/dbnomics/provider.md
---
# x dbnomics provider

Datenanbieter abfragen

## Beispiele

Beispiel: Alle Datenanbieter auflisten

```sh
x dbnomics provider
```

Beispiel: Auf 20 Anbieter begrenzen

```sh
x dbnomics provider --limit 20
```

Beispiel: Details zum Anbieter ECB abrufen

```sh
x dbnomics provider ECB
```

## Verwendung

```sh
x dbnomics provider [FLAGS]
```

## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--limit` | Anzahl der zurückzugebenden Einträge |
| `--offset` | Anzahl der zu überspringenden Einträge |
