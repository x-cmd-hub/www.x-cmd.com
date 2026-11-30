---
url: /de/mod/cron/add.md
---
# x cron add

Einen Cron-Job hinzufügen


::: tip
Unsicher, ob Ihr Cron-Ausdruck korrekt ist? Testen Sie ihn zuerst mit x cron match
:::


## Verwendung

```sh
x cron add [OPTIONS] [FLAGS] <#1> <#2>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Cron-Zeitausdruck (min Stunde Tag Monat Wochentag) |
| `#2` | Auszuführender Befehl |


## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--ns` |  | Namespace angeben (Standard: DEFAULT) |
| `--name` |  | Jobnamen angeben (muss eindeutig sein) |
| `--desc` |  | Jobbeschreibung |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--once` | Nur einmal ausführen, nach der Ausführung automatisch löschen |
