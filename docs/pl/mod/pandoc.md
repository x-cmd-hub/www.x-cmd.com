---
url: /pl/mod/pandoc.md
---
# x pandoc

pandoc to narzędzie o otwartym kodzie źródłowym do konwersji dokumentów, które pozwala przekształcać pliki między różnymi formatami, w tym Markdown, HTML i PDF.

Ten moduł preferuje użycie polecenia pandoc dostępnego w bieżącym środowisku. Jeśli nie zostanie znalezione, pomoże użytkownikowi automatycznie je pobrać i użyć.

## Przykłady

Przekonwertuj plik Markdown na plik HTML

```sh
x pandoc -s input.md -o output.html
```

Konwertuj stronę internetową do markdown

```sh
x pandoc -s -r html http://www.gnu.org/software/make -o test.md
```

Wypisz wszystkie obsługiwane formaty wejściowe

```sh
x pandoc --list-input-formats
```

Równoważne poleceniu `pandoc --help`

```sh
x pandoc -- -help
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x pandoc --](/pl/mod/pandoc/--.md) | Uruchom polecenie 'pandoc' bezpośrednio |
