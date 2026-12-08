---
url: /pl/mod/tldr.md
---
# x tldr

Treść pochodzi z projektu [tldr-pages](https://github.com/tldr-pages/tldr). Różni się to od dokumentacji pomocy. Moduł udostępnia najczęstsze przykłady użycia oraz instrukcje dla poleceń.


::: tip
Zmienne NO_COLOR, ___X_CMD_TLDR_NO_BACKGROUND i ___X_CMD_TLDR_ENABLE_COLOR wpływają na wyświetlanie dokumentów tldr
:::

::: tip Aplikacja fzf obsługuje następujące skróty funkcji:
`ctrl-w`: Przełącz zawijanie wierszy w oknie podglądu

`ctrl-R`: Zmień układ okna podglądu
:::


## Przykłady

Przykład: wyświetl typowe użycie polecenia git

```sh
x tldr git
```

Przykład: wyświetl użycie podpolecenia git checkout

```sh
x tldr git checkout
```

Przykład: interaktywnie przeglądaj wszystkie dokumenty TLDR za pomocą fzf

```sh
x tldr --fz
```

Przykład: użyj skrótu tlfz, aby uruchomić przeglądarkę fzf

```sh
x tlfz
```

Przykład: ustaw preferowany język na uproszczony chiński; następnie 'x tldr git' będzie wyświetlany po chińsku

```sh
x tldr --lang zh
```

Przykład: wyświetl bezpośrednio zawartość TLDR dla python

```sh
x tldr --cat python
```

Przykład: wyświetl ścieżkę plików dokumentacji polecenia tar

```sh
x tldr --which tar
```

Przykład: zaktualizuj zasoby dokumentacji TLDR

```sh
x tldr --update
```

## Użycie

```sh
x tldr [FLAGS] [SUB_COMMAND] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa polecenia |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--help`, `-h` | Pokaż pomoc |


## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x tldr --version](/pl/mod/tldr/--version.md) | Pokaż bieżącą wersję tldr |
| [x tldr --update](/pl/mod/tldr/--update.md) | Zaktualizuj plik zasobów tldr |
| [x tldr --ls](/pl/mod/tldr/--ls.md) | Wypisz wszystkie możliwe polecenia i przykłady kodu |
| [x tldr --lang](/pl/mod/tldr/--lang.md) | Ustaw preferowany język lub pokaż kandydatów języków (domyślnie angielski) |
| [x tldr --which](/pl/mod/tldr/--which.md) | Pokaż ścieżkę dokumentu tldr odpowiadającego poleceniu |
| [x tldr --cat](/pl/mod/tldr/--cat.md) | Wyświetl dokumenty tldr dla poleceń lub przykładów kodu w językach programowania |
| [x tldr --app](/pl/mod/tldr/--app.md) | Wyświetl dokument tldr polecenia za pomocą aplikacji |
| [x tldr --fz](/pl/mod/tldr/--fz.md) | Przeszukuj i przeglądaj strony TLDR za pomocą fzf |
