---
url: /de/mod/kimi/--cur.md
---
# x kimi --cur

Verwaltung der Standardwerte der aktuellen Sitzung


::: info
- apikey: API-Schlüssel für den Kimi-Code-Key einrichten
- model: Modell der Kimi-Code-KI einrichten
- endpoint: Endpunkt einrichten, nicht erforderlich
- proxy: Netzwerk-Proxy für API-Anfragen einrichten
:::


## Verwendung

```sh
x kimi --cur [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `apikey=` &#124; `model=` &#124; `maxtoken=` |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x kimi --cur clear](#x-kimi-cur-clear) | Alle in der aktuellen Sitzung festgelegten Standardwerte löschen und die Standardwerte des Konfigurationseintrags wiederherstellen |
| [x kimi --cur ls](#x-kimi-cur-ls) | Alle aktuellen Werte in der Sitzung auflisten |


### x kimi --cur clear

Alle in der aktuellen Sitzung festgelegten Standardwerte löschen und die Standardwerte des Konfigurationseintrags wiederherstellen


- **Verwendung**:

```sh
x kimi --cur clear
```

### x kimi --cur ls

Alle aktuellen Werte in der Sitzung auflisten


- **Verwendung**:

```sh
x kimi --cur ls
```