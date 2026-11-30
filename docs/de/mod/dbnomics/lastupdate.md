---
url: /de/mod/dbnomics/lastupdate.md
---
# x dbnomics lastupdate

Kürzlich aktualisierte Datensätze und Anbieter auflisten

## Beispiele

Beispiel: Letzte Aktualisierungen auflisten

```sh
x dbnomics lastupdate
```

Beispiel: Auf 50 Datensätze begrenzen

```sh
x dbnomics lastupdate --datasets-limit 50
```

## Verwendung

```sh
x dbnomics lastupdate [FLAGS]
```

## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--datasets-limit` | Anzahl der zurückzugebenden Datensätze (max. 100) |
| `--datasets-offset` | Anzahl der zu überspringenden Datensätze |
| `--providers-limit` | Anzahl der zurückzugebenden Anbieter (max. 100) |
| `--providers-offset` | Anzahl der zu überspringenden Anbieter |
