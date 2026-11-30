---
url: /de/mod/cpu.md
---
# x cpu

CPU-Werkzeug mit drei Modi:
- "x cpu" (Standard = sum): statische Informationen + Echtzeitlast in einer Ansicht
- "x cpu info": nur statische Hardwareinformationen (Modell, Cache, ARM-Funktionen usw.)
- "x cpu stat": nur Echtzeit-CPU-Last (gesamt + Auslastung pro Kern)

Unterstützt außerdem die Byte-Reihenfolge-Erkennung. Plattformübergreifend mit einheitlicher Ausgabe.


::: tip
Auf Apple-Silicon-Macs (z. B. M1/M2/M3) sind die ersten 2 Kerne (cpu0, cpu1) Effizienzkerne (E-Cores), während die übrigen 8 Performance-Kerne (P-Cores) sind. Führen Sie `x cpu` oder `x cpu stat` aus, um die Echtzeitlast pro Kern und den Kerntyp zu sehen.
:::


## Beispiele

Beispiel: Vollständige CPU-Übersicht anzeigen (info + stat)

```sh
x cpu
```

Beispiel: Nur statische CPU-Hardwareinformationen anzeigen

```sh
x cpu info
```

Beispiel: Grundlegende CPU-Informationen anzeigen

```sh
x cpu info --simple
```

Beispiel: Nur die Echtzeit-CPU-Last anzeigen

```sh
x cpu stat
```

Beispiel: System-Byte-Reihenfolge erkennen

```sh
x cpu endianness
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x cpu sum](/de/mod/cpu/sum.md) | Zeigt zuerst alle statischen Hardwarefelder und hängt danach die Echtzeit-CPU-Laststatistiken an (gleichbedeutend mit dem direkten Aufruf von "x cpu") |
| [x cpu info](/de/mod/cpu/info.md) | Nur statische CPU-Hardwareinformationen anzeigen — keine Laststatistiken. |
| [x cpu stat](/de/mod/cpu/stat.md) | Nur Echtzeit-CPU-Laststatistiken anzeigen — keine Hardwareinformationen. |
| [x cpu endianness](/de/mod/cpu/endianness.md) | System-Byte-Reihenfolge erkennen (l für Little-Endian, b für Big-Endian) |
