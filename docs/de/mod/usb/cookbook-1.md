---
url: /de/mod/usb/cookbook-1.md
---

# USB-Gerätegeschwindigkeiten auf einen Blick, kein Kopfrechnen mehr zwischen 2.0 und 3.0

USB-Geräte unter macOS prüfen — die Ausgabe von `ioreg` ist praktisch unlesbar. `lsusb` ist besser, zeigt die Geschwindigkeiten aber als Rohwerte. Du siehst `480000000` und musst selbst herausfinden, dass das 480Mbps von USB 2.0 sind. Kopfrechnen, nur um zu wissen, mit welcher Geschwindigkeit ein Gerät läuft.

`x usb` beschriftet die Geschwindigkeiten direkt mit 12M, 480M, 5G, 10G — die Antwort auf einen Blick.

## Schnellstart

```bash
x usb          # Detailinformationen + kompakte Tabelle (entspricht x usb sum)
```

![x usb](/de/image/mod/usb.1_1.webp)

Drei Ausgabemodi:

- **`x usb`** (also **`x usb sum`**): Detailinformationen und kompakte Tabelle zusammen, ohne ständig umschalten zu müssen
- **`x usb info`**: nur Detailinformationen, inklusive Hersteller, Produktname, Protokollversion und mehr
- **`x usb ls`**: nur kompakte Tabelle — Gerätename, Hersteller, Geschwindigkeit, Seriennummer

## FAQ

### Warum zeigen manche Geräte keine Geschwindigkeit?

Interne Bus-Geräte (wie das Trackpad eines MacBook, die Kamera, das Bluetooth-Modul) nutzen interne USB-Verbindungen, die keine standardmäßigen USB-Geschwindigkeiten melden. Diese Geräte zeigen in der Liste womöglich keinen Geschwindigkeitswert — das ist normal. Interessieren dich nur die Geschwindigkeiten von externen Laufwerken oder Hubs, kannst du diese internen Geräte einfach ignorieren.

### Wofür stehen 12M, 480M, 5G, 10G?

Das sind gut lesbare Geschwindigkeitskürzel: **12M** = USB 1.x/2.0 Full Speed (12 Mbps), **480M** = USB 2.0 Hi-Speed (480 Mbps), **5G** = USB 3.0/3.1 Gen 1 (5 Gbps), **10G** = USB 3.1 Gen 2/3.2 (10 Gbps). Du musst dir keine USB-Versionsnummern merken — schau einfach auf die Geschwindigkeit.
