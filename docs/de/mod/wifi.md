---
url: /de/mod/wifi.md
---
# x wifi

WLAN-Tool: mehrere Modi (x wifi, x wifi info, x wifi stat, x wifi scan, x wifi connect, ...), plattformübergreifend, TTY-Farbausgabe


::: tip WiFi-Tool mit mehreren Modi:
- "x wifi" (Standard = sum): Informationen zur Schnittstellenhardware + Tabelle aller verfügbaren Netzwerke
- "x wifi info": Hardwareinformationen zum WiFi-Adapter (Kartentyp, MAC, Firmware, PHY-Modi)
- "x wifi stat": kompakte Tabelle aller verfügbaren Netzwerke (aktuelles + gescanntes),

  aktuelles Netzwerk mit * markiert, wie "x disk stat"
- "x wifi scan": umliegende Netzwerke scannen, SAVED-Spalte zeigt bekannte Netzwerke
- "x wifi connect": mit einem WiFi-Netzwerk verbinden
- "x wifi enable/disable": WiFi ein-/ausschalten
- "x wifi prefer": gespeicherte/bevorzugte Netzwerke verwalten

Plattformübergreifend (macOS/Linux/Windows) mit TTY-Farbausgabe.
:::


## Beispiele

Beispiel: Vollständige WiFi-Übersicht anzeigen (info + Netzwerktabelle)

```sh
x wifi
```

Beispiel: Cache-Aktualisierung erzwingen, WiFi-Info erneut abrufen

```sh
x wifi info --fresh
```

Beispiel: Tabelle aller verfügbaren Netzwerke anzeigen

```sh
x wifi stat
```

Beispiel: Umliegende WiFi-Netzwerke scannen

```sh
x wifi scan
```

Beispiel: Mit einem gesicherten Netzwerk verbinden

```sh
x wifi connect MyNetwork mypassword
```

Beispiel: Gespeicherte Netzwerke auflisten

```sh
x wifi prefer ls
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x wifi sum](/de/mod/wifi/sum.md) | Vollständige WiFi-Übersicht anzeigen (wie bei der Ausführung von "x wifi"). |
| [x wifi info](/de/mod/wifi/info.md) | Hardwareinformationen zum WiFi-Adapter. --simple zeigt nur Schnittstelle/Karte/MAC/Status. |
| [x wifi stat](/de/mod/wifi/stat.md) | Kompakte Tabelle aller verfügbaren Netzwerke. Signal farblich: grün/cyan/gelb/rot. |
| [x wifi scan](/de/mod/wifi/scan.md) | Umliegende Netzwerke scannen. Zeigt SSID, PHY, Kanal, Sicherheit, SAVED (*=bekannt), Signal. |
| [x wifi connect](/de/mod/wifi/connect.md) | Per SSID mit WiFi verbinden. Geben Sie für gesicherte Netzwerke ein Passwort an. |
| [x wifi enable](/de/mod/wifi/enable.md) | WiFi einschalten. |
| [x wifi disable](/de/mod/wifi/disable.md) | WiFi ausschalten. |
| [x wifi prefer](/de/mod/wifi/prefer.md) | Gespeicherte Netzwerke verwalten. ls: auflisten, forget &lt;SSID&gt;: entfernen. |
