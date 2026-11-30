---
url: /de/mod/sleep.md
---
# x sleep

Pausiert die Ausführung für eine angegebene Zeit oder plant periodische Aufgaben.

Unterstützt lesbare Zeitformate wie 1s, 1m, 1h, 1d.

Bietet außerdem beacon für die periodische Ausgabe von Zeitstempeln und schd für die zeitgesteuerte Ausführung von Befehlen.


::: tip Zeitformate: s (Sekunden), m (Minuten), h (Stunden), d (Tage)
Beispiele: 30s, 5m, 2h, 1d
:::


## Beispiele

Beispiel: 5 Sekunden pausieren

```sh
x sleep 5s
```

Beispiel: 30 Sekunden pausieren

```sh
x sleep 30s
```

Beispiel: 1 Minute pausieren

```sh
x sleep 1m
```

Beispiel: 1 Minute pausieren, dann den Befehl ausführen

```sh
x sleep 1m echo "Hello"
```

Beispiel: 5 Minuten pausieren

```sh
x sleep 5m
```

Beispiel: 1 Stunde pausieren

```sh
x sleep 1h
```

Beispiel: 2 Stunden pausieren

```sh
x sleep 2h
```

Beispiel: 1 Tag pausieren

```sh
x sleep 1d
```

Beispiel: für eine zusammengesetzte Zeit pausieren (1 Stunde 30 Minuten)

```sh
x sleep 1h 30m
```

Beispiel: Alle 5 Sekunden einen Zeitstempel ausgeben (Endlosschleife)

```sh
x sleep beacon
```

Beispiel: Jede Sekunde einen Zeitstempel ausgeben

```sh
x sleep beacon 1s
```

Beispiel: Alle 10 Sekunden einen Zeitstempel ausgeben

```sh
x sleep beacon 10s
```

Beispiel: Jede Minute einen Zeitstempel ausgeben

```sh
x sleep beacon 1m
```

Beispiel: Befehl alle 5 Sekunden ausführen (unbegrenzt)

```sh
x sleep schd -i 5s echo "tick"
```

Beispiel: Befehl alle 5 Sekunden ausführen, insgesamt 10-mal

```sh
x sleep schd -i 5s -n 10 echo "tick"
```

Beispiel: ls jede Minute ausführen (unbegrenzt)

```sh
x sleep schd -i 1m -- ls -la
```

Beispiel: Tests alle 10 Sekunden ausführen, insgesamt 5-mal

```sh
x sleep schd -i 10s -n 5 -- make test
```

Beispiel: Backup-Skript jede Stunde ausführen

```sh
x sleep schd -i 1h -- backup.sh
```

Beispiel: schlafen, dann mit einem weiteren Befehl verketten

```sh
x sleep 5s && echo "Done"
```

Beispiel: In einer Schleife mit Zähler verwenden

```sh
for i in 1 2 3; do x sleep 1s; echo $i; done
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x sleep beacon](/de/mod/sleep/beacon.md) | Gibt regelmäßig Zeitstempel aus (Endlosschleife, mit Strg-C beenden) |
| [x sleep schd](/de/mod/sleep/schd.md) | Plant die Ausführung von Befehlen mit einem angegebenen Intervall |
