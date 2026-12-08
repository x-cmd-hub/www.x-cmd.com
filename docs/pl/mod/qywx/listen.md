---
url: /pl/mod/qywx/listen.md
---
# x qywx listen

Nasłuchuj wiadomości WXwork przez długotrwałe połączenie WebSocket

## Przykłady

Rozpocznij nasłuch (wyjście na stdout)

```sh
x qywx listen
```

Wyprowadzaj wiadomości w formacie JSON

```sh
x qywx listen --json
```

Rozpocznij nasłuch i zapisuj wiadomości do pliku

```sh
x qywx listen --fp
```

## Użycie

```sh
x qywx listen [FLAGS]
```

## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--fp` | Zapisuj otrzymane wiadomości do pliku danych |
| `--json` | Wyprowadzaj w formacie JSON |
