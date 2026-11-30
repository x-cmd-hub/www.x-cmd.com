---
url: /de/mod/disk/cookbook-1.md
---

# APFS-Volumes verwirren dich? x disk gruppiert nach physischer Platte

Das Nervigste an `df` unter macOS ist, wie APFS-Container eine Platte in mehrere Volumes aufteilen – df zeigt fünf oder sechs Mountpunkte, deren Summe größer ist als die tatsächliche Kapazität der Platte. Welche Platte ist voll? Das lässt sich nicht einmal sagen.

`x disk stat` gruppiert nach physischer Platte und führt Volumes desselben APFS-Containers automatisch zusammen – du musst nicht im Kopf ausrechnen, welche Volumes zur selben Platte gehören. Sieh dir die echte Nutzung pro Platte auf einen Blick an.

## Schnellstart

```bash
x disk          # Hardware-Info + Nutzungstabelle
```

![x disk](/de/image/mod/disk.1_1.webp)

Häufige Unterbefehle:

- **`x disk`**: Hardware-Info (Modell, SMART-Status, Partitionstabelle) + Nutzungstabelle, die umfassendste Variante
- **`x disk stat`**: nur die Nutzung, gruppiert nach physischer Platte, mit automatisch zusammengeführten APFS-Volumes
- **`x disk ls`**: alle Platten und Partitionen auflisten, übersichtlich strukturiert
- **`x disk mount`**: ein Gerät in ein angegebenes Verzeichnis einhängen
- **`x disk umount`**: ein eingehängtes Dateisystem aushängen
- **`x disk device`**: verfügbare Blockgeräte auflisten oder prüfen


## FAQ

### F: Warum zeigen df und x disk stat unterschiedliche Kapazitäten an?

Das liegt an den APFS-Containern. Eine physische Platte wird von APFS in Data-, Home-, VM- und weitere Volumes aufgeteilt. `df` zeigt jedes Volume einzeln an, was zu doppelter Zählung führt. `x disk stat` gruppiert nach physischer Platte und führt Volumes desselben APFS-Containers automatisch zusammen, zeigt also die echte Nutzung pro Platte.

### F: Soll ich stat oder ls verwenden?

- **`x disk stat`**: für die Nutzung – wie voll jede Platte ist und wie viel übrig ist, gruppiert nach physischer Platte
- **`x disk ls`**: für die Struktur – welche Partitionen jede Platte hat, vergleichbar mit `diskutil list` unter macOS oder `lsblk` unter Linux
- **`x disk`** (Standard): Hardware-Info und Nutzung in einer Ansicht

### F: Wie werfe ich ein USB-Laufwerk sicher aus?

`x disk eject` wirft Wechselmedien sicher aus. Ohne Argumente werden alle Wechseldatenträger ausgeworfen. Du kannst auch einen Gerätenamen (`/dev/disk3`) oder einen Mountpfad (`/Volumes/USB`) angeben. Unter macOS nutzt es `diskutil eject`, unter Linux bevorzugt es `udisksctl`.
