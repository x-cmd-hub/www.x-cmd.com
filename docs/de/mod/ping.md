---
url: /de/mod/ping.md
---
# x ping

Ping-Netzwerk-Konnektivitätstestwerkzeug zum Prüfen, ob ein Host erreichbar ist.

Unterstützt mehrere Visualisierungs-Ausgabemodi wie Heatmap, Balkendiagramm usw.

## Beispiele

Beispiel: Standardmäßig ping bing.com

```sh
x ping
```

Beispiel: Ping bing.com

```sh
x ping bing.com
```

Beispiel: 4 Ping-Pakete an 8.8.8.8 senden

```sh
x ping -c 4 8.8.8.8
```

Beispiel: Ping-Ergebnisse als Heatmap anzeigen

```sh
x ping --heatmap 8.8.8.8
```

Beispiel: Ping-Ergebnisse als Balkendiagramm anzeigen

```sh
x ping --bar bing.com
```

Beispiel: Ping-Ausgabe verarbeiten und als Heatmap anzeigen

```sh
ping bing.com | x ping vis --heatmap
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x ping --run](/de/mod/ping/--run.md) | Den ping-Befehl ausführen und die Ergebnisse grafisch anzeigen |
| [x ping vis](/de/mod/ping/vis.md) | Die Ergebnisse des eingegebenen ping-Befehls visualisieren |
| [x ping --](/de/mod/ping/--.md) | Den ping-Befehl direkt ausführen |
