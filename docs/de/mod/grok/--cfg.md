---
url: /de/mod/grok/--cfg.md
---
# x grok --cfg

Konfigurationselemente wie apikey und Modell verwalten

## Verwendung

```sh
x grok --cfg [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x grok --cfg clear](#x-grok-cfg-clear) | Alle im aktuellen Sitzung gesetzten Standardwerte löschen und die Standardwerte der Konfigurationsdaten wiederherstellen |
| [x grok --cfg cat](#x-grok-cfg-cat) | Alle aktuellen Werte der Sitzung auflisten |


### x grok --cfg clear

Alle im aktuellen Sitzung gesetzten Standardwerte löschen und die Standardwerte der Konfigurationsdaten wiederherstellen


- **Verwendung**:

```sh
x grok --cfg clear
```

### x grok --cfg cat

Alle aktuellen Werte der Sitzung auflisten


- **Verwendung**:

```sh
x grok --cfg cat
```