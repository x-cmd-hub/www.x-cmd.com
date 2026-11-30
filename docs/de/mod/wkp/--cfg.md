---
url: /de/mod/wkp/--cfg.md
---
# x wkp --cfg

Konfigurationselemente wie Proxy und API-Endpunkt verwalten


::: info
- proxy: Netzwerk-Proxy für API-Anfragen einrichten
- endpoint: API-Endpunkt für API-Anfragen festlegen, nicht erforderlich
:::


## Verwendung

```sh
x wkp --cfg [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `proxy=` &#124; `endpoint=` |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x wkp --cfg clear](#x-wkp-cfg-clear) | Alle in der aktuellen Sitzung gesetzten Standardwerte löschen und die Standardwerte der Konfiguration wiederherstellen |
| [x wkp --cfg cat](#x-wkp-cfg-cat) | Alle aktuellen Werte der Sitzung abrufen |


### x wkp --cfg clear

Alle in der aktuellen Sitzung gesetzten Standardwerte löschen und die Standardwerte der Konfiguration wiederherstellen


- **Verwendung**:

```sh
x wkp --cfg clear
```

### x wkp --cfg cat

Alle aktuellen Werte der Sitzung abrufen


- **Verwendung**:

```sh
x wkp --cfg cat
```