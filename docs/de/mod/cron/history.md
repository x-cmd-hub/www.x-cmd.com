---
url: /de/mod/cron/history.md
---
# x cron history

Ausführungsdetails für einen Cron-Job anzeigen (zeigt die neuesten, wenn der Zeitstempel fehlt)

## Verwendung

```sh
x cron history [OPTIONS] <#1> <#2>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Jobname |
| `#2` | Ausführungszeitstempel (Unix-Epoch), weglassen, um die neuesten anzuzeigen |


## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--ns` |  | Namespace angeben (Standard: DEFAULT) |
