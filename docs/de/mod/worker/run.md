---
url: /de/mod/worker/run.md
---
# x worker run

Einen Hintergrund-Worker-Prozess starten


::: tip
Ein langes Skript, das den Terminal blockiert? Mit --name benennen und im Hintergrund ausführen; Logs werden automatisch unter runner.$name gespeichert
:::


## Verwendung

```sh
x worker run [OPTIONS] [FLAGS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--ns` |  | Namespace angeben |
| `--name` |  | Worker-Namen angeben |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--` | Trennzeichen zwischen Optionen und dem auszuführenden Befehl |
