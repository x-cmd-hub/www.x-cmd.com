---
url: /de/mod/clawhub/--cfg.md
---
# x clawhub --cfg

Konfigurationselemente verwalten (anzeigen/setzen/löschen)

## Beispiele

Die aktuelle Konfiguration des clawhub-Moduls ausgeben.

```sh
x clawhub --cfg cat
```

Zurück zur Hauptseite wechseln (nützlich, wenn die Spiegel-Synchronisierung hinkt)

```sh
x clawhub --cfg endpoint="https://clawhub.ai"
```

## Verwendung

```sh
x clawhub --cfg [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x clawhub --cfg clear](#x-clawhub-cfg-clear) | Alle in der aktuellen Sitzung gesetzten Standardwerte löschen und die Standardwerte der Konfigurationsdatensätze wiederherstellen |
| [x clawhub --cfg cat](#x-clawhub-cfg-cat) | Alle aktuellen Werte in der Sitzung auflisten |


### x clawhub --cfg clear

Alle in der aktuellen Sitzung gesetzten Standardwerte löschen und die Standardwerte der Konfigurationsdatensätze wiederherstellen


- **Verwendung**:

```sh
x clawhub --cfg clear
```

### x clawhub --cfg cat

Alle aktuellen Werte in der Sitzung auflisten


- **Verwendung**:

```sh
x clawhub --cfg cat
```