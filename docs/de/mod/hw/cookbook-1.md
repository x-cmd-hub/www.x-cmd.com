---
url: /de/mod/hw/cookbook-1.md
---

# SSH in eine fremde Maschine, ein Befehl zeigt alle Peripheriegeräte

Du loggst dich per SSH in eine fremde Maschine ein und willst wissen, welche Peripheriegeräte sie hat — Bluetooth, Kamera, Akku, Thunderbolt... jeden einzeln nachzuschauen ist mühsam. `system_profiler` liefert eine Wand aus Text, und die brauchbaren Bits stecken mitten darin.

`x hw` holt alles auf einmal: Übersichtstabelle plus Netzwerkschnittstellen, damit du dir schnell ein Bild von der Hardware der Maschine machen kannst. Du hast etwas Neues eingesteckt und bist unsicher, ob es erkannt wird? Führe `x hw ls` aus und sieh nach.

## Schnellstart

```bash
x hw          # Peripherie-Übersicht + Netzwerkschnittstellen
```

![x hw](/de/image/mod/hw.1_1.webp)

`x hw` bietet drei Ausgabeformen für unterschiedliche Bedürfnisse:

- **Standardmodus**: Peripherie-Übersichtstabelle plus Liste der Netzwerkschnittstellen, für einen schnellen Überblick über die Hardware der Maschine
- **`x hw info`**: detaillierte Peripherie-Infos im Format key:value, wenn du bestimmte Parameter brauchst
- **`x hw ls`**: kompakte Tabelle mit Gerätenamen und den wichtigsten Infos, um zu prüfen, ob ein Gerät erkannt wird

## FAQ

### F: Sind die Daten in Echtzeit?

Nicht vollständig. `system_profiler`-Daten werden einen Tag zwischengespeichert, während HID-Geräte (Tastatur, Maus, Trackpad) über `ioreg` in Echtzeit abgefragt werden. Wenn du die aktuellsten Daten brauchst, erzwinge mit `x hw --fresh` eine Aktualisierung.

### F: Warum zeigen Linux und macOS unterschiedliche Peripheriegeräte?

Die beiden Plattformen nutzen unterschiedliche Datenquellen. macOS fragt über `system_profiler` und `ioreg` ab, Linux über `/sys/class`, `bluetoothctl`, `pactl`, `ip link` und andere Schnittstellen. Die unterstützten Peripherietypen und Felder unterscheiden sich je nach Plattform — das ergibt sich aus den zugrunde liegenden Schnittstellen.
