---
url: /pl/mod/claw/log.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> log

Pokaż dziennik usługi bramy (posortowany chronologicznie)


::: tip Logi zawierają przetwarzanie wiadomości i zapisy heartbeat dla wszystkich platform IM.
Domyślnie pokazywane jest ostatnie 50 wpisów logu, a następnie śledzona jest aktywna wyjście.

Obsługiwane są wielowierszowe wpisy (np. wyjście Agenta).

Logi debugowania `D|claw:` są domyślnie ukryte; użyj --debug, aby je pokazać.

Logi heartbeat są poprzedzone prefiksem [HB] dla łatwej identyfikacji.
:::


## Przykłady

Scenariusz: wyświetl ostatnie 50 wpisów logu w czasie rzeczywistym, aby zdiagnozować niedawne problemy z przetwarzaniem wiadomości lub heartbeat

```sh
x claw log
```

Scenariusz: wyświetl logi z ostatnich 30 minut

```sh
x claw log --since 30m
```

Scenariusz: wyświetl ostatnie 100 wpisów logu

```sh
x claw log --last 100
```

Scenariusz: wyświetl pełną historię logów

```sh
x claw log --all
```

Scenariusz: wyświetl pełne logi, w tym informacje debugowania claw

```sh
x claw log --debug
```

## Użycie

```sh
x claw log [OPTIONS] [FLAGS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--since` |  | Pokaż logi od podanego czasu |
| `--last` |  | Pokaż tylko ostatnie N wpisów logu najwyższego poziomu |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--all` | Wyświetl pełną historię (domyślnie pokazuje ostatnie 50 wpisów) |
| `--debug` | Pokaż logi debugowania modułu claw (domyślnie ukryte) |
