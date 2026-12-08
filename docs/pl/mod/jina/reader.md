---
url: /pl/mod/jina/reader.md
---
# x jina reader

Pobierz dane witryny

## Przykłady

Pobierz zawartość strony x-cmd i zwróć ją w formacie Markdown

```sh
x jina reader https://x-cmd.com
```

Pobierz zawartość strony x-cmd i zwróć ją w formacie HTML

```sh
x jina reader --html https://x-cmd.com
```

Pobierz zawartość strony x-cmd bez używania pamięci podręcznej lokalnie lub na serwerze

```sh
x jina reader --nocache https://x-cmd.com
```

## Użycie

```sh
x jina reader|r [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Adres URL witryny |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--html` | Wyświetl wyniki w formacie html |
| `--txt` | Wyświetl wyniki w formacie txt |
| `--md` | Wyświetl wyniki w formacie markdown |
| `--nocache` | Bez używania pamięci podręcznej lokalnie i na serwerze |
| `--screenshot` | Wyświetl zrzut ekranu |
| `--imagecaption` | Opisz zawartość obrazów na stronie |
