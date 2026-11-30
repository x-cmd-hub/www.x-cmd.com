---
url: /de/mod/tmo.md
---
# x tmo

Das Modul `tmo` führt einen Befehl mit einem angegebenen Zeitlimit aus. Nach Ablauf des Zeitlimits werden der Zielprozess und alle seine untergeordneten Prozesse zwangsbeendet.

## Beispiele

Zeitlimit nach 10 Sekunden, sleep 5 wird unterbrochen

```sh
x tmo 10 sleep 5
```

## Verwendung

```sh
x tmo
```