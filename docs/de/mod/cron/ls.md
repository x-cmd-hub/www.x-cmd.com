---
url: /de/mod/cron/ls.md
---
# x cron ls

Alle Jobs im aktuellen Namespace auflisten (TSV: name pattern desc once last_start last_end last_status last_exit_code cmd)


::: tip
TSV-Ausgabe, pipetauglich; mit x cron ls &#124; grep kombinieren, um Jobs zu filtern
:::


## Verwendung

```sh
x cron ls|list [OPTIONS] [FLAGS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--ns` |  | Namespace angeben (Standard: DEFAULT) |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--tsv` | Ausgabe im TSV-Format |
| `--auto` | Ausgabeformat automatisch erkennen |
