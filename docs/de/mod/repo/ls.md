---
url: /de/mod/repo/ls.md
---
# x repo ls

Alle geklonten Code-Repositories auflisten

## Verwendung

```sh
x repo ls [FLAGS]
```

## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--raw` | Ausgabe der rohen Pfade (provider/org/repo) |
| `--tsv` | Ausgabe im TSV-Tabellenformat (provider, owner, name, filepath) |
| `--csv` | Ausgabe im CSV-Tabellenformat |
| `--app` | Interaktiver csv-App-Browser |
| `--auto` | Auto-Modus (TTY→app, Pipe→tsv) |
