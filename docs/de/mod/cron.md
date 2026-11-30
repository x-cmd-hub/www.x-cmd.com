---
url: /de/mod/cron.md
---
# x cron

Leichter Cron-Job-Scheduler mit add, remove, list und Match-Tests.

Jobs sind nach Namespace isoliert, mit Zeitzonen-Unterstützung pro Namespace.

Unterstützt das Standard-Cron-Zeitformat (min hour day month dow).

Jeder Job wird als Verzeichnis gespeichert, das das Cron-Muster, das cmd-Skript

und eine optionale Beschreibung enthält.


::: tip Vergleich der drei: cron = wiederkehrende geplante Aufgabe (Cron-Mission mit mehreren Jobs); bgjob = einmalige Hintergrundaufgabe; worker = dauerhaft laufender Hintergrundprozess (z. B. Daemon).
Siehe x bgjob --help für den vollständigen Vergleich.
:::


## Beispiele

Beispiel: Einen Job mit Beschreibung hinzufügen, der alle 5 Minuten ausgeführt wird

```sh
x cron add --name myjob --desc "say hello" "*/5 * * * *" "echo hello"
```

Beispiel: Einen einmaligen Job hinzufügen

```sh
x cron add --once --name greeting "0 9 * * *" "echo good morning"
```

Beispiel: Alle Jobs auflisten

```sh
x cron ls
```

Beispiel: Einen Job entfernen

```sh
x cron rm myjob
```

Beispiel: Testen, ob die aktuelle Zeit einem Cron-Muster entspricht

```sh
x cron match "*/5 * * * *"
```

Beispiel: Testen, ob eine bestimmte Zeit einem Cron-Muster entspricht

```sh
x cron match "*/5 * * * *" "30 8 16 4 4"
```

Beispiel: Zeitzone für die Terminplanung im aktuellen Namespace festlegen

```sh
x cron tz Asia/Shanghai
```

Beispiel: Cron-Daemon starten

```sh
x cron service start
```

Beispiel: Daemon eines Namespaces im Vordergrund debuggen

```sh
x cron run --ns mynamespace
```

Beispiel: Einmaligen Job-Lauf manuell auslösen

```sh
x cron runonce
```

Beispiel: Einen bestimmten Job direkt zur Testzwecken ausführen

```sh
x cron exec myjob
```

Beispiel: Details der letzten Ausführung eines Jobs anzeigen

```sh
x cron history myjob
```

Beispiel: Ausführungsdetails für einen bestimmten Zeitstempel anzeigen

```sh
x cron history myjob 1715673705
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x cron add](/de/mod/cron/add.md) | Einen Cron-Job hinzufügen |
| [x cron rm](/de/mod/cron/rm.md) | Einen Job nach Namen entfernen |
| [x cron ls](/de/mod/cron/ls.md) | Alle Jobs im aktuellen Namespace auflisten (TSV: name pattern desc once last_start last_end last_status last_exit_code cmd) |
| [x cron match](/de/mod/cron/match.md) | Testen, ob eine Zeit einem Cron-Muster entspricht (standardmäßig aktuelle Zeit) |
| [x cron tz](/de/mod/cron/tz.md) | Zeitzone für die Job-Planung konfigurieren |
| [x cron run](/de/mod/cron/run.md) | Cron-Daemon im Vordergrund ausführen (Schleife, prüft und startet passende Jobs jede Minute) |
| [x cron runonce](/de/mod/cron/runonce.md) | Alle Jobs, die der aktuellen Zeit entsprechen, einmal ausführen (keine Schleife) |
| [x cron history](/de/mod/cron/history.md) | Ausführungsdetails für einen Cron-Job anzeigen (zeigt die neuesten, wenn der Zeitstempel fehlt) |
| [x cron exec](/de/mod/cron/exec.md) | Den Befehl eines bestimmten Jobs direkt ausführen (ignoriert die Cron-Zeitübereinstimmung, zum Testen) |
| [x cron service](/de/mod/cron/service.md) | Cron-Daemon verwalten |
