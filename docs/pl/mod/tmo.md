---
url: /pl/mod/tmo.md
---
# x tmo

Moduł `tmo` wykonuje polecenie z określonym limitem czasu. Po upływie limitu proces docelowy i wszystkie jego procesy potomne są wymuszane zakończane.

## Przykłady

Limit czasu po 10 sekundach, przerywa sleep 5

```sh
x tmo 10 sleep 5
```

## Użycie

```sh
x tmo
```