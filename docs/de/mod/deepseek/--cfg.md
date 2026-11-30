---
url: /de/mod/deepseek/--cfg.md
---
# x deepseek --cfg

Konfigurationselemente wie apikey und model verwalten

## Beispiele

deepseek-reasoner als Standardmodell festlegen.

```sh
x deepseek --cfg model="deepseek-reasoner"
```

Aktuelle Konfiguration des deepseek-Moduls ausgeben.

```sh
x deepseek --cfg cat
```

## Verwendung

```sh
x deepseek --cfg [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x deepseek --cfg clear](#x-deepseek-cfg-clear) | Alle in der aktuellen Sitzung gesetzten Standardwerte löschen und die Standardwerte des Konfigurationseintrags wiederherstellen |
| [x deepseek --cfg cat](#x-deepseek-cfg-cat) | Alle aktuellen Werte in der Sitzung auflisten |


### x deepseek --cfg clear

Alle in der aktuellen Sitzung gesetzten Standardwerte löschen und die Standardwerte des Konfigurationseintrags wiederherstellen


- **Verwendung**:

```sh
x deepseek --cfg clear
```

### x deepseek --cfg cat

Alle aktuellen Werte in der Sitzung auflisten


- **Verwendung**:

```sh
x deepseek --cfg cat
```