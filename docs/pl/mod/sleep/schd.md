---
url: /pl/mod/sleep/schd.md
---
# x sleep schd

Planuje uruchamianie poleceń w podanym interwale

## Użycie

```sh
x sleep schd [FLAGS] <#1> <#2>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Odstęp (format czasu, np. 5s, 1m, 2h)<br>`1s` &#124; `5s` &#124; `10s` &#124; `1m` &#124; `5m` ... |
| `#2` | Polecenie do wykonania |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `-i`, `--interval` | Odstęp między uruchomieniami (domyślnie 5s) |
| `-n` | Liczba uruchomień (domyślnie 0 = nieskończoność) |
