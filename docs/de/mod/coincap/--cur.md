---
url: /de/mod/coincap/--cur.md
---
# x coincap --cur

Verwaltung der Standardwerte der aktuellen Sitzung


::: info
- apikey: API-Schlüssel für den CoinCap-Key einrichten
- proxy: Netzwerk-Proxy für API-Anfragen einrichten
:::


## Verwendung

```sh
x coincap --cur [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `apikey=` &#124; `proxy=` |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x coincap --cur clear](#x-coincap-cur-clear) | Alle in der aktuellen Sitzung festgelegten Standardwerte löschen und die Standardwerte des Konfigurationseintrags wiederherstellen |


### x coincap --cur clear

Alle in der aktuellen Sitzung festgelegten Standardwerte löschen und die Standardwerte des Konfigurationseintrags wiederherstellen


- **Verwendung**:

```sh
x coincap --cur clear
```