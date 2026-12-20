---
url: /de/mod/disk.md
---
# x disk

Datenträgerwerkzeug: Geräteverwaltung und Mount/Unmount, plattformübergreifend einheitliche Ausgabe, TTY-Farben und maschinenlesbare --tsv-Ausgabe


::: tip Festplattentool mit Geräteverwaltung und Ein-/Aushängeoperationen
Plattformübergreifend mit TTY-Farbausgabe und --tsv-Ausgabe für stat.
:::


## Beispiele

Beispiel: Vollständige Festplattenübersicht anzeigen (Info- + Stat-Tabelle)

```sh
x disk
```

Beispiel: Nur Hardwareinformationen der Festplatten anzeigen

```sh
x disk info
```

Beispiel: Grundlegende Festplatteninformationen anzeigen

```sh
x disk info --simple
```

Beispiel: Cache zwangsweise aktualisieren und Festplatteninformationen erneut abrufen

```sh
x disk info --fresh
```

Beispiel: Tabelle zur Dateisystemnutzung anzeigen

```sh
x disk stat
```

Beispiel: TSV-Ausgabe (skriptfreundlich)

```sh
x disk stat --tsv
```

Beispiel: Datenträger und Partitionen auflisten

```sh
x disk ls
```

Beispiel: Alle Wechseldatenträger auswerfen

```sh
x disk eject
```

Beispiel: Ein bestimmtes Datenträgergerät auswerfen

```sh
x disk eject /dev/disk3
```

Beispiel: Gerät an Einhängepunkt anhängen

```sh
x disk mount /dev/sdb1 /mnt/usb
```

Beispiel: Gerät mit Optionen anhängen

```sh
x disk mount /dev/sdb1 /mnt/usb --options rw,noatime
```

Beispiel: Eingehängtes Dateisystem aushängen

```sh
x disk umount /mnt/usb
```

Beispiel: Faules Aushängen (auch wenn belegt)

```sh
x disk umount --lazy /mnt/usb
```

Beispiel: Schreibgeschützt erneut einhängen

```sh
x disk remount /mnt/usb ro
```

Beispiel: Lese-Schreib erneut einhängen

```sh
x disk remount /mnt/usb rw
```

Beispiel: Alle verfügbaren Geräte und Einhängestatus auflisten

```sh
x disk device ls
```

Beispiel: Detaillierte Geräteinformationen anzeigen

```sh
x disk device info /dev/sdb
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x disk sum](/de/mod/disk/sum.md) | Zeigt zuerst Hardwareinformationen der physischen Datenträger, dann eine Tabelle zur Dateisystemnutzung (wie "x disk" ohne Argumente) |
| [x disk info](/de/mod/disk/info.md) | Nur statische Hardwareinformationen zu Datenträgern/Bänden anzeigen — keine Nutzungsstatistiken. |
| [x disk stat](/de/mod/disk/stat.md) | Dateisystemnutzung im kompakten Tabellenformat anzeigen, gruppiert nach physischem Datenträger. |
| [x disk ls](/de/mod/disk/ls.md) | Kompakte tabellarische Auflistung der Datenträger und Partitionen anzeigen. |
| [x disk eject](/de/mod/disk/eject.md) | Wechseldatenträger auswerfen (USB-Laufwerke, optische Discs usw.). |
| [x disk mount](/de/mod/disk/mount.md) | Ein Gerät an ein Einhängeverzeichnis anhängen. |
| [x disk umount](/de/mod/disk/umount.md) | Ein eingehängtes Dateisystem aushängen. |
| [x disk remount](/de/mod/disk/remount.md) | Ein Dateisystem mit anderen Optionen erneut einhängen. |
| [x disk device](/de/mod/disk/device.md) | Verfügbare Blockgeräte auflisten oder prüfen. |
