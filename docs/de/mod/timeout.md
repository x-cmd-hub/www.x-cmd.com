---
url: /de/mod/timeout.md
---
# x timeout

Eine portable Wrapper-Anwendung rund um den Befehl `timeout` mit automatischem Fallback auf busybox/cosmo.

Unterstützt Signalwahl, erzwungenes Beenden nach Ablauf der Zeit, ausführlichen Modus, Vordergrund und Beibehaltung des Exit-Status.


::: tip
Um eine Shell-Funktion statt eines externen Befehls mit einem Zeitlimit auszuführen, verwende das Modul `tmo`
:::

::: tip
Zeitformat: 1s, 1m, 1h, 1d (Sekunden, Minuten, Stunden, Tage)
:::

::: tip
Wenn der Befehl vor dem Zeitlimit fertig ist, wird sein eigener Exit-Status zurückgegeben
:::


## Beispiele

Beispiel: Befehl mit 10 Sekunden Zeitlimit ausführen

```sh
x timeout 10s command arg1 arg2
```

Beispiel: Skript mit 30s Zeitlimit ausführen und TERM-Signal senden

```sh
x timeout -s TERM 30s ./script.sh
```

Beispiel: Skript mit 30s Zeitlimit ausführen, nach 5s zwangsweise beenden

```sh
x timeout -k 5s 30s ./script.sh
```

Beispiel: Befehl mit Zeitlimit ausführen, ausführliche Ausgabe anzeigen

```sh
x timeout --verbose 10s ping example.com
```

Beispiel: Befehl mit Zeitlimit ausführen, Exit-Status beibehalten

```sh
x timeout --preserve-status 60s some_command
```

## Verwendung

```sh
x timeout [OPTIONS] [FLAGS]
```

## Optionen

| Name, Kurzform | Standard | Beschreibung |
| ------- | ------- | ------- |
| `-s`, `--signal` |  | Das Signal festlegen, das beim Zeitlimit gesendet wird |
| `-k`, `--kill-after` |  | Nach Ablauf der Zeit eine Weile warten, bevor der Prozess zwangsweise beendet wird |


## Flags

| Name, Kurzform | Beschreibung |
| ------- | ------- |
| `--verbose`, `-v` | Ausführliche Ausgabe anzeigen |
| `--preserve-status` | Exit-Status des Befehls auch beim Zeitlimit beibehalten |
