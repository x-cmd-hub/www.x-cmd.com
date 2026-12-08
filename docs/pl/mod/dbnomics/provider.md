---
url: /pl/mod/dbnomics/provider.md
---
# x dbnomics provider

Odpytywać dostawców danych

## Przykłady

Przykład: wypisz wszystkich dostawców danych

```sh
x dbnomics provider
```

Przykład: ogranicz do 20 dostawców

```sh
x dbnomics provider --limit 20
```

Przykład: pobierz szczegóły dostawcy EBC

```sh
x dbnomics provider ECB
```

## Użycie

```sh
x dbnomics provider [FLAGS]
```

## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--limit` | Liczba elementów do zwrócenia |
| `--offset` | Liczba elementów do pominięcia |
