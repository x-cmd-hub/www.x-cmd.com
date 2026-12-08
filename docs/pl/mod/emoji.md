---
url: /pl/mod/emoji.md
---
# x emoji

Wypisz emojis

## Przykłady

Przykład: wyświetl wszystkie emojis w aplikacji interaktywnej

```sh
x emoji
```

Przykład: wypisz wszystkie emojis

```sh
x emoji ls
```

Przykład: wypisz emojis z grupy smileys/face-smiling

```sh
x emoji ls smileys face-smiling
```

Przykład: wypisz emojis z grupy smileys w formacie CSV

```sh
x emoji ls smileys --csv
```

Przykład: wypisz emojis w formacie tabeli

```sh
x emoji ls --table
```

Przykład: wypisz wszystkie grupy emojis

```sh
x emoji ls --group
```

Przykład: zaktualizuj lokalny pakiet zasobów emojis

```sh
x emoji update
```

Przykład: wyświetl ścieżkę pamięci podręcznej zasobów emojis

```sh
x emoji which
```
## Wprowadzenie



Moduł emoji służy do wyświetlania wyrażeń emoji.


1. Wyświetlanie emoji w aplikacji TUI:
  - Użytkownicy mogą znaleźć odpowiednie emoji, wyszukując interaktywnie w terminalu słowa kluczowe emoji.
  - Albo filtrować według typu emoji w obrębie kategorii za pomocą skrótu `f`.
2. Wyświetlanie emoji według kategorii: użytkownicy mogą użyć parametru `--group`, aby zobaczyć wszystkie emoji pogrupowane.



## Użycie z funkcją motywu



Dzięki funkcji emoji w motywie użytkownicy mogą dodawać zabawne emoji do promptu motywu, na przykład
```
# Na przykład dodaj piłkę nożną
x theme feature use emoji "⚽️ "
```

Szczegóły znajdziesz w [wprowadzeniu motywu do emoji](/pl/theme/emoji.md).

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x emoji ls](/pl/mod/emoji/ls.md) | Wyświetl emojis |
| [x emoji update](/pl/mod/emoji/update.md) | Zaktualizuj lokalny pakiet zasobów emojis |
| [x emoji which](/pl/mod/emoji/which.md) | Sprawdź ścieżkę pamięci podręcznej pakietu zasobów emojis |
