---
url: /pl/mod/pick.md
---
# x pick

Twórz interaktywne listy wyboru oparte na opcjach w terminalu


::: tip
W środowisku zsh czasem trzeba określić polecenie funkcji ładowania przez `___X_CMD_PICK_SHBIN_CODE`
:::


## Przykłady

Zbiera informacje o plikach i tworzy w terminalu interaktywną listę wyboru na podstawie policzonej zawartości

```sh
stat `ls | x pick`
```

Wymienia zawartość katalogu plików "$___X_CMD_ROOT_MOD" i tworzy w terminalu interaktywną listę wyboru na podstawie wymienionej zawartości

```sh
x pick ls "$___X_CMD_ROOT_MOD"
```

Tworzy w terminalu interaktywną listę wyboru na podstawie wymienionej zawartości i pozwala wybrać do dwóch elementów. Klawisz [Tab] służy do zaznaczania i odznaczania

```sh
ls | x pick --limit 2
```

Tworzy w terminalu interaktywną listę wyboru przedstawioną w dwóch kolumnach na podstawie kolumn wymienionej zawartości

```sh
ls | x pick --col 2
```

Pobierz listę danych ze zmiennej ___X_CMD_PICK_DATA

```sh
___X_CMD_PICK_DATA="$(ls)"; x pick
```

## Użycie

```sh
x pick
```