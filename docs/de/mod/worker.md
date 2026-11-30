---
url: /de/mod/worker.md
---
# x worker

Hintergrund-Worker-Prozessmanager mit Start, Stop, Abfrage, Lebendprüfung und Liste.

Trennt Worker nach Namespace und Name und verwendet den Prozess-Fingerabdruck zur Lebendprüfung.


::: tip Dreiervergleich: worker = dauerhaft laufender Hintergrundprozess (z. B. Daemon); bgjob = einmalige Hintergrundaufgabe; cron = wiederkehrende geplante Aufgabe.
Siehe x bgjob --help für den vollständigen Vergleich.
:::


## Beispiele

Beispiel: Einen Hintergrund-Worker namens mytask starten

```sh
x worker run --name mytask -- my_command arg1
```

Beispiel: Den Hintergrund-Worker namens mytask beenden

```sh
x worker stop --name mytask
```

Beispiel: Prüfen, ob der Worker lebt

```sh
x worker isalive --name mytask
```

Beispiel: Worker-Informationen anzeigen (PID, Startzeit, Status)

```sh
x worker info --name mytask
```

Beispiel: Alle Worker auflisten

```sh
x worker ls
```

Beispiel: Worker in einem benutzerdefinierten Namespace starten

```sh
x worker run --ns myapp --name worker1 -- my_script.sh
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x worker run](/de/mod/worker/run.md) | Einen Hintergrund-Worker-Prozess starten |
| [x worker stop](/de/mod/worker/stop.md) | Den angegebenen Worker-Prozess beenden und seine Statusdatei entfernen |
| [x worker isalive](/de/mod/worker/isalive.md) | Prüfen, ob der angegebene Worker-Prozess noch läuft |
| [x worker info](/de/mod/worker/info.md) | Worker-Details anzeigen |
| [x worker ls](/de/mod/worker/ls.md) | Alle Worker auflisten |
