---
url: /pl/mod/keyring/get_.md
---
# x keyring get_

get przyjazny skryptom — zapisuje do zmiennej; do dokładnego round-tripu w skryptach


::: tip
Różnica względem `get`: zapisuje do zmiennej powłoki zamiast na stdout — brak końcowego znaku nowej linii od `$()`, przydatne, gdy wartość ma być zachowana co do bajtu lub poddana ponownej obróbce.
:::


## Przykłady

Przechwyć hasło do $x_ w bieżącej powłoce do dalszego przetwarzania

```sh
x keyring get_ github
```

## Użycie

```sh
x keyring get_ [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa service |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--ns`, `--namespace` | nazwa przestrzeni nazw (domyślnie x-cmd-&lt;UID&gt;) |
