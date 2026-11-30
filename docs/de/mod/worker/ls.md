---
url: /de/mod/worker/ls.md
---
# x worker ls

Alle Worker auflisten


::: tip Standardmäßig TSV. Die Spalten sind: name (Worker-Name), pid (Prozess-ID), fingerprint (Prozess-Fingerabdruck), stime (Startzeitstempel), state (ongoing / done).
Für strukturierte Ausgabe --json oder --yml verwenden.
:::


## Verwendung

```sh
x worker ls [OPTIONS] [FLAGS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--ns` |  | Namespace angeben |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--tsv` | Ausgabe im TSV-Format |
| `--json` | Ausgabe im JSON-Format |
| `--yml` | Ausgabe im YAML-Format |
