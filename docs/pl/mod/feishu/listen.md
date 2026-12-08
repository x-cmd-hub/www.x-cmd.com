---
url: /pl/mod/feishu/listen.md
---
# x feishu listen

Nasłuch wiadomości Feishu metodą długiego odpytywania


::: tip Istnieją dwa tryby nasłuchiwania:
1. --admin — Tryb czatu prywatnego (domyślnie), nasłuchuje prywatnych rozmów między twórcą bota a botem
2. --group — Tryb czatu grupowego, automatycznie pobiera listę wszystkich grup i nasłuchuje każdej z nich, jeśli chat_id nie został podany
:::

::: tip Istnieją dwa tryby wyjścia:
1. --fp — Zapisuj odebrane wiadomości do pliku danych (domyślna ścieżka ~/.x-cmd-feishu/data_&lt;chat_id&gt;.tsv)
2. --json — Wypisuj wiadomości w formacie JSON na wyjście standardowe
:::


## Przykłady

Uruchom nasłuch long-polling dla wiadomości Feishu (tryb czatu prywatnego)

```sh
x feishu listen
```

Nasłuchuj w trybie czatu prywatnego

```sh
x feishu listen --admin
```

Nasłuchuj w trybie czatu grupowego wszystkich wiadomości grupowych

```sh
x feishu listen --group
```

Nasłuchuj w trybie czatu grupowego wiadomości wskazanej grupy

```sh
x feishu listen --group <chat_id>
```

Uruchom nasłuch i zapisuj wiadomości do pliku danych

```sh
x feishu listen --fp
```

Wyświetl wiadomości w formacie JSON

```sh
x feishu listen --json
```

## Użycie

```sh
x feishu listen [OPTIONS] [FLAGS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--group` |  | Nasłuchuj w trybie czatu grupowego; jeśli chat_id nie jest podany, automatycznie pobierana jest cała lista grup |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--admin` | Nasłuchuj w trybie czatu prywatnego |
| `--fp` | Zapisz otrzymane wiadomości do pliku danych |
| `--json` | Wyświetl wiadomości w formacie JSON |
