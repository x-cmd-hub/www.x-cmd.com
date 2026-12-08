---
url: /pl/mod/rg.md
---
# x rg

rg (ripgrep) to nowoczesne narzędzie wyszukiwania podobne do grepa, które obsługuje rekurencyjne wyszukiwanie wierszy pasujących do wzorca regex w bieżącym katalogu.

`x rg` to moduł rozszerzający oparty na poleceniu rg, zaprojektowany w celu poprawy komfortu pracy z rg. Konkretne usprawnienia są następujące:
1. Uproszczona instalacja rg: Jeśli rg nie zostanie znalezione w bieżącym środowisku, `x rg` pobierze i zainstaluje rg za pośrednictwem systemu x-cmd pkg w sposób nienaruszający środowiska użytkownika.
2. Zapewnia polecenie `--fzfapp`: oferuje interaktywny sposób używania polecenia rg z narzędziem fzf.


::: tip Skróty klawiszowe w trybie interaktywnym:
`alt-a`: Zaznacz wszystkie pasujące elementy

`alt-d`: Odznacz wszystkie zaznaczone elementy

`ctrl-/`: Ukryj lub pokaż okno podglądu

`ctrl-o`: Edytuj zaznaczone elementy w edytorze

`ctrl-t`: Przełączaj się między trybami wyszukiwania Ripgrep i Fzf
:::


## Przykłady

Użycie fzf do udostępnienia interaktywnej aplikacji wyszukiwania dla rg w bieżącym katalogu

```sh
x rg
```

Użycie fzf do udostępnienia interaktywnej aplikacji, która pozwala rg przetworzyć wyniki polecenia `x ascii`.

```sh
x ascii | x rg
```

Użyj fzf do udostępnienia interaktywnej aplikacji wyszukiwania z rg dla wskazanego katalogu lub pliku

```sh
x rg --fzfapp ~/.x-cmd.root
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x rg --fzfapp](/pl/mod/rg/--fzfapp.md) | Użycie fzf do udostępnienia interaktywnej aplikacji dla rg |
| [x rg --cmd](/pl/mod/rg/--cmd.md) | Uruchom polecenie rg bezpośrednio |
