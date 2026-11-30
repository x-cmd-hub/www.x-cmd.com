---
url: /de/mod/mistral/--cur.md
---
# x mistral --cur

Verwaltung der Standardwerte der aktuellen Sitzung


::: info
- apikey: API-Key von Mistral festlegen
- model: Modell von Mistral AI festlegen
- endpoint: Endpunkt festlegen, nicht erforderlich
- proxy: Netzwerkproxy für API-Anfragen einrichten
:::


## Verwendung

```sh
x mistral --cur [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x mistral --cur clear](#x-mistral-cur-clear) | Alle im aktuellen Sitzungsbereich festgelegten Standardwerte löschen und die Standardwerte des Konfigurationsdatensatzes wiederherstellen |
| [x mistral --cur ls](#x-mistral-cur-ls) | Alle aktuellen Werte in der Sitzung auflisten |


### x mistral --cur clear

Alle im aktuellen Sitzungsbereich festgelegten Standardwerte löschen und die Standardwerte des Konfigurationsdatensatzes wiederherstellen


- **Verwendung**:

```sh
x mistral --cur clear
```

### x mistral --cur ls

Alle aktuellen Werte in der Sitzung auflisten


- **Verwendung**:

```sh
x mistral --cur ls
```