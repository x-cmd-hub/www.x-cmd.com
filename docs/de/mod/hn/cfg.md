---
url: /de/mod/hn/cfg.md
---
# x hn cfg

Konfigurationselemente wie Speicherzeit der Daten, Datenort und Proxy usw. verwalten

## Verwendung

```sh
x hn cfg [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `story_timeout=` &#124; `index_timeout=` &#124; `datadir=` &#124; `proxy=` |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x hn cfg clear](#x-hn-cfg-clear) | Alle in der aktuellen Sitzung gesetzten Standardwerte löschen und auf die Standardwerte des Konfigurationsdatensatzes zurücketzen |
| [x hn cfg cat](#x-hn-cfg-cat) | Alle aktuellen Werte in der Sitzung auflisten |


### x hn cfg clear

Alle in der aktuellen Sitzung gesetzten Standardwerte löschen und auf die Standardwerte des Konfigurationsdatensatzes zurücketzen


- **Verwendung**:

```sh
x hn cfg clear
```

### x hn cfg cat

Alle aktuellen Werte in der Sitzung auflisten


- **Verwendung**:

```sh
x hn cfg cat
```