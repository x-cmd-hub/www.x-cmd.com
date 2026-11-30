---
url: /de/mod/cron/rm.md
---
# x cron rm

Einen Job nach Namen entfernen


::: tip
Vor dem Löschen sicherstellen? Zuerst mit x cron ls prüfen
:::


## Verwendung

```sh
x cron rm [OPTIONS] <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Jobname (alte Positionalsyntax, --name bevorzugt) |


## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--ns` |  | Namespace angeben (Standard: DEFAULT) |
| `--name` |  | Jobname |
