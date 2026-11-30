---
url: /de/mod/gemini/--cur.md
---
# x gemini --cur

Verwaltung der Standardwerte der aktuellen Sitzung


::: info
- apikey: API-Schlüssel für den Gemini-Schlüssel einrichten
- model: Das Modell von Gemini AI festlegen
- endpoint: Endpunkt festlegen, nicht erforderlich
- proxy: Den Netzwerk-Proxy für API-Anfragen einrichten
:::


## Verwendung

```sh
x gemini --cur [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `proxy=` &#124; `endpoint=` |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x gemini --cur clear](#x-gemini-cur-clear) | Alle in der aktuellen Sitzung gesetzten Standardwerte löschen und die Standardwerte der Konfiguration wiederherstellen |


### x gemini --cur clear

Alle in der aktuellen Sitzung gesetzten Standardwerte löschen und die Standardwerte der Konfiguration wiederherstellen


- **Verwendung**:

```sh
x gemini --cur clear
```