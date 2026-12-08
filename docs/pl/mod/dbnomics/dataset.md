---
url: /pl/mod/dbnomics/dataset.md
---
# x dbnomics dataset

Odpytywać zbiory danych

## Przykłady

Przykład: wypisz wszystkie zbiory danych EBC

```sh
x dbnomics dataset ECB
```

Przykład: ogranicz do 20 zbiorów danych

```sh
x dbnomics dataset --limit 20 ECB
```

Przykład: pobierz szczegóły zbioru danych ECB/CIS

```sh
x dbnomics dataset ECB CIS
```

## Użycie

```sh
x dbnomics dataset [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Kod dostawcy |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--limit` | Liczba elementów do zwrócenia |
| `--offset` | Liczba elementów do pominięcia |
