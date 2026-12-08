---
url: /pl/mod/cron/match.md
---
# x cron match

Sprawdź, czy czas pasuje do wzorca cron (domyślnie używa bieżącego czasu)


::: tip
Przetestuj wyrażenie cron poleceniem match, zanim dodasz je jako zadanie
:::


## Użycie

```sh
x cron match <#1> <#2>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Wyrażenie czasu cron |
| `#2` | Czas do testowania (format: min godzina dzień miesiąc dzień tygodnia), domyślnie bieżący czas |
