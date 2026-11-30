---
url: /de/mod/ps.md
---
# x ps

PS-Prozessstatus-Ansicht zur Anzeige von Informationen über laufende Prozesse.

Unterstützt interaktive Anzeige, mehrere Ausgabeformate (CSV, JSON, TSV) und mehr.

## Beispiele

Beispiel: Prozesse mit der interaktiven csv-App anzeigen

```sh
x ps
```

Beispiel: Prozesse interaktiv mit fzf anzeigen

```sh
x ps fz
```

Beispiel: Startzeit des aktuellen Prozesses abrufen

```sh
x ps stime
```

Beispiel: Startzeit von PID 1234 abrufen

```sh
x ps stime 1234
```

Beispiel: Ausgabe im CSV-Format

```sh
x ps --csv
```

Beispiel: ps-Daten in das JSON-Format konvertieren

```sh
ps -ef | x ps --tojson
```

Beispiel: Prozessinformationen im JSON-Format ausgeben

```sh
x ps --json
```

Beispiel: ps-aux-Ausgabe in CSV konvertieren

```sh
ps aux | x ps --tocsv
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x ps fz](/de/mod/ps/fz.md) | Prozesse interaktiv mit fzf anzeigen |
| [x ps stime](/de/mod/ps/stime.md) | Startzeit des Prozesses als Zeitstempel abrufen |
| [x ps tree](/de/mod/ps/tree.md) | Prozessbaum mittels BFS-Traversierung anzeigen.

Unterstützt mehrere Ausgabeformate und kann anhand von stdout automatisch erkannt werden. |
| [x ps monitor](/de/mod/ps/monitor.md) | CPU-/Speichernutzung einer einzelnen PID einmal pro Sekunde abfragen und am Ende eine YAML-Zusammenfassung mit min/max/avg für cpu, rss_kb, threads und (unter Linux) children ausgeben. Die Standardanzahl der Messungen beträgt 5; mit -c 0 wird bis zu Strg-C oder Prozessende fortlaufend ausgeführt. |
| [x ps --tocsv](/de/mod/ps/--tocsv.md) | ps-Daten in das CSV-Format konvertieren |
| [x ps --tojson](/de/mod/ps/--tojson.md) | ps-Daten in das JSON-Format konvertieren |
