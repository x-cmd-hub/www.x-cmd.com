---
url: /de/mod/display.md
---
# x display

Anzeigewerkzeug mit vier Modi:
- "x display" (Standard = sum): detaillierte Anzeigeinformationen + kompakte Anzeigetabelle
- "x display info": detaillierte Anzeigeeigenschaften im Format key:value

  (Name, Typ, Auflösung, Bildwiederholrate, Verbindung, Seriennummer, Produkt-/Hersteller-ID)
- "x display ls": kompakte Tabelle (DISPLAY, TYPE, RESOLUTION, REFRESH, CONNECTION)
- "x display stat": Echtzeit-Anzeigestatus (Helligkeit)

Plattformübergreifend (macOS/Linux/Windows) mit TTY-Farbeunterstützung.

Datenquellen:

  macOS — system_profiler SPDisplaysDataType (Text + JSON)

  Linux — xrandr (mit Fallback auf /sys/class/drm)

  Windows — wmic Win32_DesktopMonitor

## Beispiele

Beispiel: Vollständige Anzeigeübersicht anzeigen (info + ls-Tabelle)

```sh
x display
```

Beispiel: Nur Anzeigedetails anzeigen

```sh
x display info
```

Beispiel: Cache-Zwang neu laden, Anzeigeinformationen erneut abrufen

```sh
x display info --fresh
```

Beispiel: Displays in kompakter Tabelle auflisten

```sh
x display ls
```

Beispiel: Echtzeit-Helligkeitsstatus anzeigen

```sh
x display stat
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x display sum](/de/mod/display/sum.md) | Vollständige Übersicht anzeigen (entspricht x display). |
| [x display info](/de/mod/display/info.md) | Detaillierte Anzeigeeigenschaften im Format key:value anzeigen. |
| [x display ls](/de/mod/display/ls.md) | Kompakte Anzeigetabelle anzeigen. |
| [x display stat](/de/mod/display/stat.md) | Anzeigestatus in Echtzeit anzeigen. |
