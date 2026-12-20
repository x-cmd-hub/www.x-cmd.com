---
url: /de/mod/usb.md
---
# x usb

USB-Tool: drei Modi (x usb, x usb info, x usb ls), plattformübergreifend, TTY-Farbausgabe


::: tip USB-Tool mit drei Modi:
- "x usb" (Standard = sum): detaillierte Geräteinformationen + kompakte Gerätetabelle
- "x usb info": detaillierte USB-Geräteinformationen im key:value-Format

  (Name, Hersteller, Seriennummer, Geschwindigkeit, Produkt-ID, Hersteller-ID, Geräteversion, Standort)
- "x usb ls": kompakte Gerätetabelle (DEVICE, VENDOR, SPEED, SERIAL)

Plattformübergreifend (macOS/Linux) mit TTY-Farbausgabe.

Die Geschwindigkeit zeigt lesbare Labels: 12M (USB 1.1), 480M (USB 2.0),

5G (USB 3.0), 10G (USB 3.1/3.2).
:::


## Beispiele

Beispiel: Vollständige USB-Übersicht anzeigen (Tabelle info + ls)

```sh
x usb
```

Beispiel: Nur USB-Geräteinformationen anzeigen

```sh
x usb info
```

Beispiel: USB-Geräte in kompakter Tabelle auflisten

```sh
x usb ls
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x usb sum](/de/mod/usb/sum.md) | Vollständige USB-Übersicht anzeigen (entspricht x usb). |
| [x usb info](/de/mod/usb/info.md) | Detaillierte USB-Geräteinformationen im key:value-Format anzeigen. |
| [x usb ls](/de/mod/usb/ls.md) | Kompakte USB-Gerätetabelle anzeigen. |
