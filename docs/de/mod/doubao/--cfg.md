---
url: /de/mod/doubao/--cfg.md
---
# x doubao --cfg

Konfigurationselemente wie apikey und Modell verwalten

## Beispiele

Das Standardmodell auf doubao-seed-evolving setzen.

```sh
x doubao --cfg model="doubao-seed-evolving"
```

Die aktuelle Konfiguration des doubao-Moduls ausgeben.

```sh
x doubao --cfg cat
```

## Verwendung

```sh
x doubao --cfg [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x doubao --cfg clear](#x-doubao-cfg-clear) | Alle im aktuellen Sitzung gesetzten Standardwerte löschen und die Standardwerte der Konfigurationsdatensätze wiederherstellen |
| [x doubao --cfg cat](#x-doubao-cfg-cat) | Alle aktuellen Werte der Sitzung auflisten |


### x doubao --cfg clear

Alle im aktuellen Sitzung gesetzten Standardwerte löschen und die Standardwerte der Konfigurationsdatensätze wiederherstellen


- **Verwendung**:

```sh
x doubao --cfg clear
```

### x doubao --cfg cat

Alle aktuellen Werte der Sitzung auflisten


- **Verwendung**:

```sh
x doubao --cfg cat
```