---
url: /pl/mod/man.md
---
# x man

Ulepszone polecenie man do interaktywnego przeglądania i wyszukiwania stron man, ze szybką referencją tldr i wyjaśnieniem wiersza poleceń

## Przykłady

Przykład: interaktywnie przeglądaj wszystkie strony man za pomocą fzf

```sh
x man
```

Przykład: wyświetl stronę man polecenia ssh

```sh
x man ssh
```

Przykład: wyświetl szybką referencję tldr dla ssh

```sh
x man :ssh
```

Przykład: wyszukaj strony man zawierające 'disk'

```sh
x man -k disk
```

Przykład: wyświetl i wybierz strony man za pomocą fzf

```sh
x man --fzf
```

Przykład: wyjaśnij opcje polecenia tar za pomocą mankier

```sh
x man --explain "tar -czvf"
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x man -k](/pl/mod/man/-k.md) | Znajdź słowo kluczowe na stronach man |
| [x man --explain](/pl/mod/man/--explain.md) | Wyjaśnij polecenia za pomocą mankier |
| [x man --fzf](/pl/mod/man/--fzf.md) | Wyświetl wszystkie strony man w bieżącym systemie za pomocą fzf |
