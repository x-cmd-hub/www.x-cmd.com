---
url: /de/mod/lms/--cfg.md
---
# x lms --cfg

Konfiguration verwalten

## Verwendung

```sh
x lms --cfg [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `model=` &#124; `endpoint=` &#124; `maxtoken=` &#124; `temperature=` |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x lms --cfg clear](#x-lms-cfg-clear) | Alle im Standard der aktuellen Sitzung festgelegten Werte löschen und auf die Standardwerte der Konfiguration zurücketzen |
| [x lms --cfg cat](#x-lms-cfg-cat) | Alle aktuellen Werte in der Sitzung auflisten |


### x lms --cfg clear

Alle im Standard der aktuellen Sitzung festgelegten Werte löschen und auf die Standardwerte der Konfiguration zurücketzen


- **Verwendung**:

```sh
x lms --cfg clear
```

### x lms --cfg cat

Alle aktuellen Werte in der Sitzung auflisten


- **Verwendung**:

```sh
x lms --cfg cat
```