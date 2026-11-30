---
url: /de/mod/gcal/cfg.md
---
# x gcal cfg

Konfigurationsdateien und Einstellungen verwalten, etwa Ländercode und Kalendertyp

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gcal cfg clear](#x-gcal-cfg-clear) | Alle in der aktuellen Sitzung gesetzten Standardwerte löschen und auf die Standardwerte des Konfigurationseintrags zurückkehren |
| [x gcal cfg cat](#x-gcal-cfg-cat) | Alle aktuellen Werte der Sitzung auflisten |
| [x gcal cfg set](#x-gcal-cfg-set) | Standardwerte für die aktuelle Sitzung festlegen, einschließlich Ländercode und Kalendertyp |


### x gcal cfg clear

Alle in der aktuellen Sitzung gesetzten Standardwerte löschen und auf die Standardwerte des Konfigurationseintrags zurückkehren


- **Verwendung**:

```sh
x gcal cfg|--cfg clear
```

### x gcal cfg cat

Alle aktuellen Werte der Sitzung auflisten


- **Verwendung**:

```sh
x gcal cfg|--cfg cat
```

### x gcal cfg set

Standardwerte für die aktuelle Sitzung festlegen, einschließlich Ländercode und Kalendertyp


- **Verwendung**:

```sh
x gcal cfg|--cfg set [SUB_COMMAND] <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `cc=` &#124; `type=` |


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x gcal cfg set cc=](#x-gcal-cfg-set-cc) | Standard-Ländercode für Feiertagskalender |
| [x gcal cfg set type=](#x-gcal-cfg-set-type) | Kalenderformattyp |


### x gcal cfg set cc=

Standard-Ländercode für Feiertagskalender


- **Verwendung**:

```sh
x gcal cfg|--cfg set cc=
```

### x gcal cfg set type=

Kalenderformattyp


- **Verwendung**:

```sh
x gcal cfg|--cfg set type=
```