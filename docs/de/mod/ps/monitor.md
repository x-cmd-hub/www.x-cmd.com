---
url: /de/mod/ps/monitor.md
---
# x ps monitor

CPU-/Speichernutzung einer einzelnen PID einmal pro Sekunde abfragen und am Ende eine YAML-Zusammenfassung mit min/max/avg für cpu, rss_kb, threads und (unter Linux) children ausgeben. Die Standardanzahl der Messungen beträgt 5; mit -c 0 wird bis zu Strg-C oder Prozessende fortlaufend ausgeführt.

## Beispiele

Beispiel: PID 1234 überwachen, standardmäßig 5 Messungen

```sh
x ps monitor 1234
```

Beispiel: 60 Messungen (etwa 1 Minute)

```sh
x ps monitor --count 60 1234
```

Beispiel: fortlaufend ausführen, mit Strg-C beenden

```sh
x ps monitor --count 0 1234
```

## Verwendung

```sh
x ps monitor <#1>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Ziel-Prozess-ID |
