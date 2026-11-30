---
url: /de/mod/wifi/cookbook-1.md
---

# Nicht nur WLAN-Infos ansehen — scannen, verbinden und gespeicherte Netzwerke verwalten

Die WLAN-Befehle unter macOS sind lang und schwer zu merken — `networksetup` verlangt schon zum Scannen eine lange Parameterkette, und bei `airport` musst du erst noch den Pfad herausfinden. Du bist vor Ort im Einsatz oder hilfst jemandem bei Netzwerkproblemen? An diese Befehle kommst du trotzdem nie wieder.

`x wifi` zeigt nicht nur Informationen an — es scannt, verbindet und verwaltet gespeicherte Netzwerke. Die Signalstärke ist farblich markiert, damit du nicht raten musst, welches Netzwerk das stärkere ist.

## Schnellstart

```bash
x wifi                        # Adapter-Info + verfügbare Netzwerke
```

![x wifi](/de/image/mod/wifi.1_1.webp)

Die Unterbefehle sind nach Zweck sortiert:

- **`x wifi`**: Adapter-Info + verfügbare Netzwerke, ein schneller Überblick über die aktuelle WLAN-Umgebung
- **`x wifi scan`**: APs in der Nähe durchsuchen, Signalstärke farblich markiert
- **`x wifi connect SSID password`**: direkt mit dem WLAN verbinden
- **`x wifi prefer ls`**: alle gespeicherten Netzwerke auflisten

## FAQ

### Warum zeigen viele SSIDs `<redacted>` in den Scan-Ergebnissen?

Das ist eine Datenschutz-Einschränkung von macOS. Ab macOS 10.15 können Apps ohne aktivierte Standortdienste nicht auf WLAN-SSIDs zugreifen. Abhilfe: Öffne Systemeinstellungen → Datenschutz & Sicherheit → Standortdienste und aktiviere die Standortdienste für deine Terminal-App (Terminal, iTerm2 usw.).

### Was ist der Unterschied zwischen stat und scan?

- **`x wifi stat`**: zeigt alle verfügbaren Netzwerke (aktuelle Verbindung + gescannte), wobei die aktuelle Verbindung in der Spalte CUR mit `*` markiert ist, dazu Adapter-Typ und Statusinformationen
- **`x wifi scan`**: scannt nur die Netzwerke in der Nähe, mit einer zusätzlichen Spalte SAVED, die bekannte oder bevorzugte Netzwerke kennzeichnet
- Kurz gesagt: stat konzentriert sich darauf, mit was du verbunden bist, scan darauf, was in deiner Nähe ist

### Wie verbinde ich mich mit einem Unternehmensnetzwerk (EAP / 802.1X)?

`x wifi connect` unterstützt derzeit nur WPA/WPA2 Personal (Standard-Passwortauthentifizierung). Unternehmens-taugliche EAP/802.1X-Authentifizierung (wie PEAP, EAP-TLS, EAP-TTLS usw.) wird nicht unterstützt.
