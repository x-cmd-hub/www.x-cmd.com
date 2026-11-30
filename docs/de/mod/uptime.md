---
url: /de/mod/uptime.md
---
# x uptime

Verbesserter Befehl `uptime` mit strukturierter YAML-Ausgabe.

Zeigt Systemlaufzeit, angemeldete Benutzer und Lastdurchschnitte (1/5/15 Min.).

Unterstützt native uptime-, busybox- und cosmo-Backends (für Windows).



Der Lastdurchschnitt gibt an, wie ausgelastet das System ist - die Anzahl der

Prozesse, die auf CPU oder E/A warten. Drei Werte zeigen kurzfristige (1 Min.),

mittelfristige (5 Min.) und langfristige (15 Min.) Trends.


::: tip Windows hat kein natives uptime. x uptime verwendet automatisch das cosmo-Binary.
Weitere Infos zu cosmo gibt es mit `x cosmo -h`.
:::


## Beispiele

Laufzeit und Last im YAML-Format anzeigen (Standard)

```sh
x uptime
```

Rohausgabe des Befehls uptime anzeigen

```sh
x uptime --raw
```

Laufzeit in Sekunden ausgeben

```sh
x uptime get
```

Kumulative Leerlaufsekunden seit dem Boot ausgeben (Summe aller Kerne)

```sh
x uptime idle
```

Laufzeit, Anzahl der Kerne und Leerlaufanteil anzeigen

```sh
x uptime summary
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x uptime get](/de/mod/uptime/get.md) | Systemlaufzeit in Sekunden ausgeben |
| [x uptime get_](/de/mod/uptime/get_.md) | Interne Schnittstelle, gibt die Laufzeit in Sekunden über die Variable x_ zurück |
| [x uptime idle](/de/mod/uptime/idle.md) | Kumulative Leerlaufsekunden seit dem Boot ausgeben (Summe aller Kerne) |
| [x uptime idle_](/de/mod/uptime/idle_.md) | Interne Schnittstelle, gibt die Leerlaufsekunden über die Variable x_ zurück |
| [x uptime summary](/de/mod/uptime/summary.md) | Systemlaufzeit, Anzahl der CPU-Kerne und Leerlaufanteil anzeigen |
