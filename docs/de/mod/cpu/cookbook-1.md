---
url: /de/mod/cpu/cookbook-1.md
---

# Kein sysctl mehr durchwühlen, um CPU-Infos zu bekommen

Manchmal brauchen Skripte CPU-Infos für Verzweigungslogik: Wie viele Kerne, welche Architektur, wie viele P-Kerne und E-Kerne. `sysctl -a | grep cpu` flutet das Terminal – die nützlichen Felder stecken darin, und du musst sie selbst herausfischen.

`x cpu` legt die wichtigen Felder direkt hin und zeigt außerdem die Echtzeitlast bis hinunter zur Auslastung pro Kern.

## Schnellstart

```bash
x cpu              # Hardware-Info + Echtzeitlast
```

![x cpu](/de/image/mod/cpu.1_1.webp)

Die Subbefehle von `x cpu` sind nach Zweck geordnet:

- **`x cpu`**: Hardware-Info und Echtzeitlast in einer Ansicht, der am häufigsten genutzte Modus
- **`x cpu info`**: nur Hardware-Info – Architektur, Kernanzahl, P-/E-Kerne, Frequenz und weitere statische Felder
- **`x cpu stat`**: nur Echtzeitlast, bis hinunter zur Auslastung pro Kern
- **`x cpu endianness`**: Byte-Order erkennen, praktisch beim Cross-Compiling

## FAQ

### Q: Zeigt stat einen Fehler oder keine Daten?

Auf macOS braucht `x cpu stat` python3, um System-APIs aufzurufen (`host_statistics64` für die Gesamtauslastung, `host_processor_info` für die Auslastung pro Kern). Unter Linux liest es direkt `/proc/stat`, ganz ohne zusätzliche Abhängigkeiten.

### Q: Wie nutze ich P-Kerne und E-Kerne in Skripten?

P-Kerne sind Performance-Kerne (hohe Frequenz, großer Cache), E-Kerne sind Effizienz-Kerne (niedriger Verbrauch). Für die konkrete Nutzung in Skripten schau im Abschnitt „Compile-Tuning“ weiter oben nach. Ein paar praktische Tipps:

- **Compile-Tuning**: Die Anzahl der P-Kerne bestimmt die optimale Parallelität für `make -j`, üblicherweise setzt man P-Kerne + 1
- **Planung von Hintergrundaufgaben**: Begrenze Aufgaben mit niedriger Priorität (wie Log-Rotation, Backup-Synchronisation) auf die Anzahl der E-Kerne, damit sie nicht mit den P-Kernen um Ressourcen konkurrieren
- **Performance-Monitoring**: In der Auslastung pro Kern von `x cpu stat` sind die ersten N Kerne in der Regel P-Kerne – achte darauf, ob deren Last ausgewogen ist

### Q: Zeigt info zu viele Felder – worauf soll ich achten?

Für einen schnellen Überblick über die CPU-Spezifikationen reicht `x cpu info --simple`. Die vollständige Ausgabe hilft bei der Skriptintegration oder beim tiefen Debugging, mit Feldern wie der Cache-Hierarchie (L1/L2/L3), Flags, ARM-Feature-Flags und weiteren Details auf tiefer Ebene.
