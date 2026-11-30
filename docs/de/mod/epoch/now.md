---
url: /de/mod/epoch/now.md
---
# x epoch now

Prüfen, ob ein Zeitstempel innerhalb einer Dauer ab jetzt liegt (--le und/oder --ge erforderlich)


::: tip
Cron-Job läuft zu häufig? Im Skript beendet `x epoch now --le 1m $(cat ts.txt)` mit 1, wenn es nicht innerhalb 1 Minute liegt
:::

::: tip
Ganzzahliges epoch nutzt Sekundenpräzision; epoch mit Dezimalstellen (z. B. 1710000000.123) nutzt automatisch Millisekundenpräzision, is erkennt das ebenfalls
:::


## Beispiele

Beispiel: Prüfen, ob der Zeitstempel innerhalb der letzten 5 Minuten liegt (typische Token-Ablaufprüfung)

```sh
x epoch now --le 5m 1710000000
```

Beispiel: Prüfen, ob der Zeitstempel zwischen 10 Minuten und 1 Stunde alt ist

```sh
x epoch now --le 1h --ge 10m 1710000000
```

Beispiel: 30-Tage-TTL für den Zeitstempel im Benutzer-Cache-Verzeichnis prüfen

```sh
x epoch now --le 30d -f "$HOME/.local/cache/myapp.start.epoch"
```

## Verwendung

```sh
x epoch now
```