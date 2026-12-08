---
url: /pl/mod/pkg/ll.md
---
# x pkg ll

Wypisz wszystkie pakiety dostępne w metadanych

## Przykłady

Wypisz wszystkie dostępne pakiety

```sh
x pkg ll
```

Wypisz wszystkie pakiety w formacie CSV

```sh
x pkg ll --csv
```

Filtruj pakiety pasujące do 'jq'

```sh
x pkg ll --filter jq
```

## Użycie

```sh
x pkg ll [FLAGS]
```

## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--csv` | Wypisz listę pakietów w formacie CSV |
| `--filter` | Filtruj listę pakietów według słowa kluczowego (dopasowanie rozmyte) |
