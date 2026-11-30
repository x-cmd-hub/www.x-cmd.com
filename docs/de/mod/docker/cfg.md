---
url: /de/mod/docker/cfg.md
---
# x docker cfg

Konfigurationsdateien und Einstellungen des Docker-Moduls verwalten

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x docker cfg clear](#x-docker-cfg-clear) | Alle Sitzungsstandards löschen und zu den Standards der Konfigurationsdatei zurückkehren |
| [x docker cfg cat](#x-docker-cfg-cat) | Alle aktuellen Standardwerte der Sitzung anzeigen |
| [x docker cfg set](#x-docker-cfg-set) | Standardwerte für die aktuelle Docker-Sitzung festlegen, die vom Modul verwendet werden |


### x docker cfg clear

Alle Sitzungsstandards löschen und zu den Standards der Konfigurationsdatei zurückkehren


- **Verwendung**:

```sh
x docker cfg|--cfg clear
```

### x docker cfg cat

Alle aktuellen Standardwerte der Sitzung anzeigen


- **Verwendung**:

```sh
x docker cfg|--cfg cat
```

### x docker cfg set

Standardwerte für die aktuelle Docker-Sitzung festlegen, die vom Modul verwendet werden


- **Verwendung**:

```sh
x docker cfg|--cfg set [SUB_COMMAND] <#n>
```

- **Argumente**:


| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `refitcnmirror=` &#124; `snapdefault=` |


- **Unterbefehle**:


| Name | Beschreibung |
| ------- | ------- |
| [x docker cfg set refitcnmirror=](#x-docker-cfg-set-refitcnmirror) | China-Spiegelserver bei der Image-Erstellung verwenden (aktivieren oder deaktivieren) |
| [x docker cfg set snapdefault=](#x-docker-cfg-set-snapdefault) | Standard-Image für die snap-basierte Ausführung |


### x docker cfg set refitcnmirror=

China-Spiegelserver bei der Image-Erstellung verwenden (aktivieren oder deaktivieren)


- **Verwendung**:

```sh
x docker cfg|--cfg set refitcnmirror=
```

### x docker cfg set snapdefault=

Standard-Image für die snap-basierte Ausführung


- **Verwendung**:

```sh
x docker cfg|--cfg set snapdefault=
```