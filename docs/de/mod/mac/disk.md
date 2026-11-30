---
url: /de/mod/mac/disk.md
---
# x mac disk

Datenträgerverwaltung

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x mac disk list](#x-mac-disk-list) | Die Liste der Datenträger anzeigen |
| [x mac disk info](#x-mac-disk-info) | Die Datenträgerinformationen anzeigen |
| [x mac disk eject](#x-mac-disk-eject) | Alle auswerfbaren Datenträger auswerfen |
| [x mac disk fs](#x-mac-disk-fs) | Die vom MacOS-Betriebssystem unterstützten Dateisystemtypen auflisten |


### x mac disk list

Die Liste der Datenträger anzeigen


- **Verwendung**:

```sh
x mac disk list|ls
```

### x mac disk info

Die Datenträgerinformationen anzeigen


- **Verwendung**:

```sh
x mac disk info <#1>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#1` | Datenträgerkennung, z. B. /dev/disk0. |


### x mac disk eject

Alle auswerfbaren Datenträger auswerfen


- **Verwendung**:

```sh
x mac disk eject
```

### x mac disk fs

Die vom MacOS-Betriebssystem unterstützten Dateisystemtypen auflisten


- **Verwendung**:

```sh
x mac disk fs
```