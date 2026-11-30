---
url: /de/mod/moonshot/--cur.md
---
# x moonshot --cur

Verwaltung der Standardwerte der aktuellen Sitzung


::: info
- apikey: API-Schlüssel von Moonshot festlegen
- model: Modell der Moonshot-KI festlegen
- endpoint: Endpunkt festlegen, nicht erforderlich
- proxy: Netzwerk-Proxy für API-Anfragen einrichten
:::


## Verwendung

```sh
x moonshot --cur [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x moonshot --cur clear](#x-moonshot-cur-clear) | Alle in der aktuellen Sitzung gesetzten Standardwerte löschen und die Standardwerte der Konfiguration wiederherstellen |
| [x moonshot --cur ls](#x-moonshot-cur-ls) | Alle aktuellen Werte in der Sitzung auflisten |


### x moonshot --cur clear

Alle in der aktuellen Sitzung gesetzten Standardwerte löschen und die Standardwerte der Konfiguration wiederherstellen


- **Verwendung**:

```sh
x moonshot --cur clear
```

### x moonshot --cur ls

Alle aktuellen Werte in der Sitzung auflisten


- **Verwendung**:

```sh
x moonshot --cur ls
```