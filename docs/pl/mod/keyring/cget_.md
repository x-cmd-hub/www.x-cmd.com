---
url: /pl/mod/keyring/cget_.md
---
# x keyring cget_

cget przyjazny skryptom — odczyt z iCloud Keychain do zmiennej; do dokładnego round-tripu w skryptach


::: tip
Różnica względem `cget`: zapisuje do zmiennej powłoki zamiast na stdout — brak końcowego znaku nowej linii od `$()`.
:::


## Użycie

```sh
x keyring cget_ [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa service |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--ns`, `--namespace` | nazwa przestrzeni nazw (domyślnie x-cmd-keyring, współdzielona między urządzeniami Apple) |
