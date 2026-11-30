---
url: /de/mod/free/cookbook-3.md
---

# Linux-Speichermodell und die Interpretation von x free

## Die Wahrheit über die Linux-Speicherstatistik

Der Linux-Kernel verfolgt eine **opportunistische Cache-Strategie**: Freier Speicher wird genutzt, um Dateidaten zu cachen; sobald Anwendungen Speicher brauchen, wird der Cache sofort wieder freigegeben.

`x free` liest `/proc/meminfo`, um einen Überblick über den Speicher zu liefern:

```
              total       used        free   shared  buff/cache   available
Mem:          31Gi        25Gi       2.1Gi    1.2Gi       4.2Gi        5.8Gi
Swap:         3.0Gi       2.5Gi      471Mi
```

## Bedeutung der Felder

| Feld | Quelle | Beschreibung |
|-------|--------|--------------|
| **total** | MemTotal | Physischer Speicher insgesamt |
| **used** | MemTotal - MemFree | Belegter Speicher (inklusive Cache) |
| **free** | MemFree | Vollständig freier Speicher |
| **shared** | Shmem | Gemeinsam genutzter Speicher (tmpfs usw.) |
| **buff/cache** | Buffers + Cached | Datei-Cache und Puffer |
| **available** | MemAvailable | Vom Kernel geschätzter verfügbarer Speicher |

**Die entscheidende Einsicht**: Ein hoher `used`-Wert bedeutet keinen Speicherdruck, denn `buff/cache` kann jederzeit zurückgewonnen werden.

## Identitäten

```
total = used + free
used  = Anwendungen + Kernel-Daten + buff/cache
available ≈ free + rückgewinnbarer buff/cache
```

`available` ist ein vom Kernel geschätzter Wert und liegt in der Regel unter `free + buff/cache`, weil ein Teil des Caches aus aktiven Dateiseiten besteht, die nicht sofort verworfen werden können.

## Unterschiede zur macOS-Version

Die macOS-Version nutzt eine **Detail/vm_stat-Zwei-Ebenen-Sicht**, um die komplexe Speicherkomprimierung zu beherrschen, während die Linux-Version beim **einlagigen Standardformat** bleibt:

- Linux hat keinen Mechanismus zur Speicherkomprimierung (keine compressed-Spalte)
- Linux `buff/cache` entspricht macOS `cache + purgeable`
- Linux verwendet das Standardformat des Befehls `free`, damit der Umstieg für Nutzer einfach ist

## Farbcodierung

| Element | Farbe | Bedeutung |
|---------|-------|-----------|
| **Mem:/Swap:** Beschriftung | Cyan | Speicherkennzeichnung |
| **used** | Wechselt mit der Auslastung | >80 % rot, 50-80 % gelb, <50 % grün |
| **free/available** | Wechselt mit der Verfügbarkeit | Grün bei ausreichender, rot bei knapper Ausstattung |
| **buff/cache** | Grün | Rückgewinnbarer Cache |

Die Farben zeigen den Grad des Speicherdrucks an, nicht die absolute Rückgewinnbarkeit.

## Wann man sich Sorgen machen sollte

| Szenario | Kriterium | Empfehlung |
|----------|-----------|------------|
| 🟢 **Gesund** | `available` > 20 % von total | Keine Maßnahme nötig |
| 🟡 **Beobachten** | `available` < 10 % von total | Verlauf im Auge behalten |
| 🔴 **Gefahr** | `available` < 5 % von total | Apps schließen oder Speicher aufrüsten |

**Swap-Nutzung**: Wenig Swap ist normal, über 80 % bedeuten schweren Speichermangel.
