---
url: /pl/mod/telegram/listen.md
---
# x telegram listen

Długie odpytywanie wiadomości Telegram

## Przykłady

Uruchom nasłuch długiego odpytywania wiadomości Telegram

```sh
x telegram listen
```

Uruchom nasłuch i zapisz wiadomości w pliku danych

```sh
x telegram listen --fp
```

Wyświetlaj wiadomości w formacie JSON

```sh
x telegram listen --json
```

## Użycie

```sh
x telegram listen [FLAGS]
```

## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--fp` | Zapisz odebrane wiadomości w pliku danych |
| `--json` | Wyświetlaj wiadomości w formacie JSON |
| `--timeout` | Limit czasu w sekundach |
| `--offset` | Początkowe przesunięcie |
