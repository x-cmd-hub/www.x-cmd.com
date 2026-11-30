---
url: /de/mod/webtop/--cur.md
---
# x webtop --cur

Die webtop-Konfiguration, die die aktuelle Sitzung verwaltet

## Beispiele

Wenn die aktuelle Sitzung so eingerichtet wird, dass der webtop-Container aktiviert ist, wird standardmäßig die Ubuntu-Systemumgebung verwendet

```sh
x webtop --cur os=ubuntu
```

Alle aktuellen Werte in der Sitzung auflisten

```sh
x webtop --cur ls
```

## Verwendung

```sh
x webtop --cur|cur [SUB_COMMAND] <#n>
```

## Argumente

| Argument | Beschreibung |
| ------- | ------- |
| `#n` | `os=` &#124; `desktop=` &#124; `timezone=` &#124; `locale=` &#124; `user=` ... |


## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x webtop --cur clear](#x-webtop-cur-clear) | Alle in der aktuellen Sitzung gesetzten Standardwerte löschen und die Standardwerte der Konfigurationsdatensätze wiederherstellen |
| [x webtop --cur ls](#x-webtop-cur-ls) | Alle aktuellen Werte in der Sitzung auflisten |


### x webtop --cur clear

Alle in der aktuellen Sitzung gesetzten Standardwerte löschen und die Standardwerte der Konfigurationsdatensätze wiederherstellen


- **Verwendung**:

```sh
x webtop --cur|cur clear
```

### x webtop --cur ls

Alle aktuellen Werte in der Sitzung auflisten


- **Verwendung**:

```sh
x webtop --cur|cur ls
```