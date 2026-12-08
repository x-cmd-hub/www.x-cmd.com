---
url: /pl/mod/aur.md
---
# x aur

`x aur` to narzędzie wspomagające AUR stworzone dla użytkowników Arch Linux. Współpracuje z fzf, zapewniając płynny interaktywny interfejs, który pozwala intuicyjnie filtrować i wybierać pakiety.

Ponadto oferuje funkcje przeglądania rankingów popularnych pakietów (top) oraz analizy popularności pakietów (stat), pomagając szybko znaleźć wysokiej jakości i popularne aplikacje w AUR.

## Przykłady

Interaktywnie przeszukuj i przeglądaj listy pakietów za pomocą fzf, odpowiednik 'x aur fz'

```sh
x aur
```

Wyświetl szczegóły pakietu 'x-cmd'

```sh
x aur info x-cmd
```

Wyświetl 200 najpopularniejszych aplikacji w AUR

```sh
x aur top 200
```

Wymień pakiety w formacie TSV (wartości rozdzielone tabulatorami)

```sh
x aur ls --csv
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x aur fz](/pl/mod/aur/fz.md) | Interaktywnie przeszukuj i przeglądaj listy pakietów za pomocą fzf |
| [x aur info](/pl/mod/aur/info.md) | Wyświetl szczegółowe informacje o pakiecie |
| [x aur ls](/pl/mod/aur/ls.md) | Wyświetl listę pakietów |
| [x aur top](/pl/mod/aur/top.md) | Wymień najpopularniejsze pakiety (domyślnie wyświetla 1000) |
| [x aur update](/pl/mod/aur/update.md) | Zaktualizuj listę pakietów AUR |
| [x aur stat](/pl/mod/aur/stat.md) | Przeanalizuj i wyświetl rozkład popularności pakietów AUR według przedziałów, w tym najwyższej wartości popularności i liczby pakietów w każdym przedziale |
