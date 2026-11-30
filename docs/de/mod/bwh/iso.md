---
url: /de/mod/bwh/iso.md
---
# x bwh iso

Verwalten Sie die ISO-Abbilder Ihrer VPS.

## Beispiele

Installierte Abbild-Informationen anzeigen und bereitstellen.

```sh
x bwh iso
```

Informationen zum derzeit installierten Abbild anzeigen

```sh
x bwh iso current
```

Das ISO-Abbild, von dem gestartet wird, auf ubuntu-20.04-x86_64 setzen

```sh
x bwh iso mount ubuntu-20.04-x86_64
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x bwh iso current](#x-bwh-iso-current) | Aktuelle Spiegel-Informationen anzeigen |
| [x bwh iso ls](#x-bwh-iso-ls) | Die Liste der verfügbaren Betriebssysteme anzeigen |
| [x bwh iso unmount](#x-bwh-iso-unmount) | Entfernt das ISO-Abbild und konfiguriert die VM zum Start vom primären Speicher. |
| [x bwh iso mount](#x-bwh-iso-mount) | Legt das ISO-Abbild fest, von dem gestartet wird. |


### x bwh iso current

Aktuelle Spiegel-Informationen anzeigen


- **Verwendung**:

```sh
x bwh iso current
```

### x bwh iso ls

Die Liste der verfügbaren Betriebssysteme anzeigen


- **Verwendung**:

```sh
x bwh iso ls
```

### x bwh iso unmount

Entfernt das ISO-Abbild und konfiguriert die VM zum Start vom primären Speicher.


- **Verwendung**:

```sh
x bwh iso unmount
```

### x bwh iso mount

Legt das ISO-Abbild fest, von dem gestartet wird.


- **Verwendung**:

```sh
x bwh iso mount
```