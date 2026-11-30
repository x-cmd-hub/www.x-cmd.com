---
url: /de/mod/hw.md
---
# x hw

Hardware-Peripherietool mit drei Modi: x hw (Standard = sum), x hw info, x hw ls, x hw --fresh. Plattformübergreifend (macOS/Linux) mit TTY-Farbausgabe.

## Beispiele

Beispiel: Vollständige Peripherieübersicht anzeigen (Peripherie + Netzwerk)

```sh
x hw
```

Beispiel: Detaillierte Peripherieinformationen anzeigen

```sh
x hw info
```

Beispiel: Alle Peripheriegeräte in kompakter Tabelle auflisten

```sh
x hw ls
```

Beispiel: Cache erzwungen aktualisieren und Übersicht anzeigen

```sh
x hw --fresh
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x hw sum](/de/mod/hw/sum.md) | Standard-Unterbefehl (wie das Ausführen von bare x hw). Zeigt die Peripherieübersichtstabelle und dann die Netzwerkschnittstellentabelle an. |
| [x hw info](/de/mod/hw/info.md) | Detaillierte Peripherieinformationen im Format key:value anzeigen. Abschnitte: Bluetooth, Audio, Kamera, Kartenleser, Akku, Thunderbolt, HID. |
| [x hw ls](/de/mod/hw/ls.md) | Kompakte Gerätetabelle mit den Spalten TYPE, DEVICE, DETAIL anzeigen. |
