---
url: /pl/mod/sysctl.md
---
# x sysctl

Rozszerzony moduł dla sysctl, którego celem jest zapewnienie bardziej intuicyjnego sposobu przeglądania parametrów jądra.

Obsługuje tryb interaktywny, wiele formatów wyjścia oraz elastyczne filtrowanie, co znacznie ułatwia przeglądanie i analizę parametrów jądra.

## Przykłady

Wyświetla parametry jądra w interaktywnej aplikacji TUI, jeśli wyjście jest kierowane do terminala, w przeciwnym razie w formacie TSV

```sh
x sysctl
```

Interaktywnie przeszukuj i przeglądaj parametry jądra za pomocą fzf

```sh
x sysctl fz
```

Wypisz parametry jądra w formacie TSV (wartości rozdzielone tabulatorami)

```sh
x sysctl --tsv
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x sysctl fz](/pl/mod/sysctl/fz.md) | Interaktywnie przeszukuj i przeglądaj parametry jądra za pomocą fzf |
