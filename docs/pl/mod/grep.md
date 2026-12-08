---
url: /pl/mod/grep.md
---
# x grep

grep to potężne narzędzie do wyszukiwania tekstu, służące do wyszukiwania wierszy

pasujących do określonych wzorców w plikach lub na standardowym wejściu.

Ten moduł wykorzystuje fzf, aby zapewnić interaktywną aplikację dla grepa,

umożliwiając przeglądanie wyników poleceń w czasie rzeczywistym.

## Przykłady

Przykład: Uruchom aplikację interaktywną, aby przeszukiwać bieżący katalog

```sh
x grep
```

Przykład: Użyj interaktywnego wyszukiwania fzf

```sh
x grep --fz
```

Przykład: Odbierać dane z potoku i przeszukiwać interaktywnie

```sh
x ascii | x grep
```

Przykład: Przeszukać wskazany katalog

```sh
x grep --fzfapp ~/.x-cmd.root
```

Przykład: Uruchom polecenie grep bezpośrednio

```sh
x grep --cmd "pattern" file.txt
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x grep --fz](/pl/mod/grep/--fz.md) | Użyj fzf, aby zapewnić interaktywną aplikację dla grepa |
| [x grep --cmd](/pl/mod/grep/--cmd.md) | Uruchom polecenie grep bezpośrednio |
