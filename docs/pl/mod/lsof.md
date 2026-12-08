---
url: /pl/mod/lsof.md
---
# x lsof

Rozszerzony moduł dla lsof, oferujący bardziej intuicyjne środowisko interaktywne i bardziej elastyczne wyjście danych.

Obsługuje wyświetlanie otwartych plików w aplikacji TUI, integruje fzf do interaktywnego wyszukiwania i umożliwia eksport wyników w formatach TSV, CSV lub surowych danych do dalszego przetwarzania.

## Przykłady

Wyświetla otwarte pliki w interaktywnej aplikacji TUI, jeśli wyjście jest kierowane do terminala, w przeciwnym razie w formacie TSV

```sh
x lsof
```

Interaktywnie wyszukuj i przeglądaj otwarte pliki za pomocą fzf

```sh
x lsof fz
```

Wypisz otwarte pliki w formacie TSV (wartości rozdzielone tabulatorem)

```sh
x lsof --tsv
```

Wyświetl otwarte pliki w aplikacji TUI

```sh
x lsof --app
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x lsof fz](/pl/mod/lsof/fz.md) | Interaktywnie wyszukuj i przeglądaj otwarte pliki za pomocą fzf |
