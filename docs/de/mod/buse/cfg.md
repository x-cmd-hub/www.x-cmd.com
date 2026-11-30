---
url: /de/mod/buse/cfg.md
---
# x buse cfg

Konfigurationsdateien und Einstellungen des buse-Moduls verwalten

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x buse cfg clear](#x-buse-cfg-clear) | Alle Sitzungsstandardwerte löschen und auf die Standardwerte der Konfigurationsdatei zurücksetzen |
| [x buse cfg cat](#x-buse-cfg-cat) | Alle aktuellen Standardwerte der Sitzung anzeigen |
| [x buse cfg set](#x-buse-cfg-set) | Standardwerte für die aktuelle, vom Modul verwendete buse-Sitzung festlegen |


### x buse cfg clear

Alle Sitzungsstandardwerte löschen und auf die Standardwerte der Konfigurationsdatei zurücksetzen


- **Verwendung**:

```sh
x buse cfg|--cfg clear
```

### x buse cfg cat

Alle aktuellen Standardwerte der Sitzung anzeigen


- **Verwendung**:

```sh
x buse cfg|--cfg cat
```

### x buse cfg set

Standardwerte für die aktuelle, vom Modul verwendete buse-Sitzung festlegen


- **Verwendung**:

```sh
x buse cfg|--cfg set [SUB_COMMAND] <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `model=` &#124; `headless=` &#124; `mcp=` |


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x buse cfg set model=](#x-buse-cfg-set-model) | Zu verwendendes Modell |
| [x buse cfg set headless=](#x-buse-cfg-set-headless) | Browser-Headless-Modus aktivieren oder deaktivieren |
| [x buse cfg set mcp=](#x-buse-cfg-set-mcp) | MCP-Servermodus aktivieren oder deaktivieren |


### x buse cfg set model=

Zu verwendendes Modell


- **Verwendung**:

```sh
x buse cfg|--cfg set model=
```

### x buse cfg set headless=

Browser-Headless-Modus aktivieren oder deaktivieren


- **Verwendung**:

```sh
x buse cfg|--cfg set headless=
```

### x buse cfg set mcp=

MCP-Servermodus aktivieren oder deaktivieren


- **Verwendung**:

```sh
x buse cfg|--cfg set mcp=
```