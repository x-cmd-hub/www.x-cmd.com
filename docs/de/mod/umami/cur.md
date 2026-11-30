---
url: /de/mod/umami/cur.md
---
# x umami cur

Umami-Modulkonfiguration zur Verwaltung der aktuellen Sitzung

## Verwendung

```sh
x umami cur|--cur [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `token=` &#124; `endpoint=` |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x umami cur clear](#x-umami-cur-clear) | Alle in der aktuellen Sitzung gesetzten Standardwerte löschen und die Standardwerte der Konfigurationsdatensätze wiederherstellen |
| [x umami cur ls](#x-umami-cur-ls) | Alle aktuellen Werte in der Sitzung auflisten |


### x umami cur clear

Alle in der aktuellen Sitzung gesetzten Standardwerte löschen und die Standardwerte der Konfigurationsdatensätze wiederherstellen


- **Beispiele**:

Alle Einstellungen der aktuellen Sitzung löschen

```sh
x umami cur clear
```

- **Verwendung**:

```sh
x umami cur|--cur clear
```

### x umami cur ls

Alle aktuellen Werte in der Sitzung auflisten


- **Beispiele**:

Aktuelle Sitzungskonfiguration anzeigen

```sh
x umami cur ls
```

- **Verwendung**:

```sh
x umami cur|--cur ls
```