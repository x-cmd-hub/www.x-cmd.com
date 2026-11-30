---
url: /de/mod/display/cookbook-1.md
---

# Mehrere Monitore verwirren dich? x display ordnet sie in einer Tabelle

Wenn mehrere Monitore angeschlossen sind, herauszufinden, welcher welcher ist, welche Auflösung sie haben und über welchen Port sie verbunden sind, bedeutet, sich durch die Systemeinstellungen zu wühlen – endloses Klicken. Das Debuggen von Anzeigeproblemen ist noch schlimmer – macOS hat keinen direkten Befehl, um die aktuelle Helligkeit pro Bildschirm abzufragen.

`x display` bringt all das in einer einzigen Tabelle unter.

## Schnellstart

```bash
x display          # ausführliche Infos + kompakte Tabelle
```

![x display](/de/image/mod/display.1_1.webp)

Zwei Modi, zwischen denen du wechseln kannst:

- **`x display`**: ausführliche Infos und kompakte Tabelle zusammen, die umfassendste Variante
- **`x display ls`**: nur die kompakte Tabelle – Auflösung, Bildwiederholrate, Verbindungstyp, Hauptmonitor-Markierung
- **`x display stat`**: aktuelle Helligkeit pro Bildschirm

## FAQ

### F: Warum zeigt info eine andere Auflösung an, als ich sehe?

macOS-Retina-Displays kennen zwei Begriffe: "logische Auflösung" und "physische Pixelauflösung". Die Systemeinstellungen zeigen die logische Auflösung (z. B. 2560x1440), während `x display info` auch die Pixelauflösung anzeigt (z. B. 5120x2880). Beide stehen im Verhältnis 2:1 zueinander – das ist kein Anzeigefehler.

### F: Fehlt bei stat die Helligkeit für einen Bildschirm?

`x display stat` holt die Helligkeit über die CoreDisplay-API (macOS) oder xrandr (Linux). Einige externe Monitore unterstützen keine Helligkeitsabfrage (vor allem ältere HDMI-Modelle), daher fehlen für diese Bildschirme die Helligkeitswerte. Details findest du im Abschnitt "DDC/CI und Helligkeitssteuerung" weiter oben.

### F: Welche Verbindungstypen gibt es?

`x display` zeigt den Verbindungstyp des Monitors. Gängige Typen sind: **HDMI**, **USB-C / DisplayPort** (USB-C Alt Mode), **Thunderbolt**. Der genau angezeigte Typ hängt von der tatsächlichen Verbindung zwischen Monitor und Kabel ab und wird unter macOS über `system_profiler` ermittelt.

### F: Ein neuer Monitor taucht nach dem Hot-Plugging nicht in ls auf?

Die Anzeigedaten werden zwischengespeichert. Nach dem Hot-Plugging erzwingst du mit dem Flag `--fresh` eine Aktualisierung:

```bash
x display ls --fresh       # alle Displays neu erkennen
```
