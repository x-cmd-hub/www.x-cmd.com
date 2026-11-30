---
url: /de/mod/cron/run.md
---
# x cron run

Cron-Daemon im Vordergrund ausführen (Schleife, prüft und startet passende Jobs jede Minute)


::: tip
Zum Debuggen zeigt der Vordergrund die Echtzeitausgabe; für den Produktivbetrieb x cron service start verwenden
:::


## Verwendung

```sh
x cron run [OPTIONS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `--ns` |  | Namespace angeben (Standard: DEFAULT) |
| `--fp` |  | Pfad zum Joblistenverzeichnis angeben |
