---
url: /pl/mod/timeout.md
---
# x timeout

Przenośna nakładka na polecenie `timeout` z automatycznym przejściem na busybox/cosmo.

Obsługuje wybór sygnału, wymuszone zakończenie po upływie czasu, tryb szczegółowy, tryb pierwszoplanowy oraz zachowanie kodu wyjścia.


::: tip
Aby ustawić limit czasu dla funkcji powłoki zamiast dla zewnętrznego polecenia, użyj modułu `tmo`
:::

::: tip
Format czasu: 1s, 1m, 1h, 1d (sekundy, minuty, godziny, dni)
:::

::: tip
Jeśli polecenie zakończy się przed upływem czasu, zakończy się własnym kodem wyjścia
:::


## Przykłady

Przykład: Uruchom polecenie z 10-sekundowym limitem czasu

```sh
x timeout 10s command arg1 arg2
```

Przykład: Uruchom skrypt z 30-sekundowym limitem czasu, wyślij sygnał TERM

```sh
x timeout -s TERM 30s ./script.sh
```

Przykład: Uruchom skrypt z 30-sekundowym limitem czasu, wymuś zakończenie po 5 s

```sh
x timeout -k 5s 30s ./script.sh
```

Przykład: Uruchom polecenie z limitem czasu, pokaż szczegółowe wyjście

```sh
x timeout --verbose 10s ping example.com
```

Przykład: Uruchom polecenie z limitem czasu, zachowaj kod wyjścia

```sh
x timeout --preserve-status 60s some_command
```

## Użycie

```sh
x timeout [OPTIONS] [FLAGS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `-s`, `--signal` |  | Określ sygnał wysyłany po upływie limitu czasu |
| `-k`, `--kill-after` |  | Po upływie limitu czasu odczekać chwilę, a następnie wymusić zakończenie procesu |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--verbose`, `-v` | Pokaż szczegółowe wyjście |
| `--preserve-status` | Zachowaj kod wyjścia polecenia nawet po przekroczeniu limitu czasu |
