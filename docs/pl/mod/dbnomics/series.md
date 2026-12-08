---
url: /pl/mod/dbnomics/series.md
---
# x dbnomics series

Odpytywać szeregi czasowe

## Przykłady

Przykład: wypisz wszystkie serie zbioru danych ECB/CIS

```sh
x dbnomics series ECB CIS
```

Przykład: uwzględnij obserwacje

```sh
x dbnomics series --observations ECB CIS
```

Przykład: pobierz obserwacje dla wybranej serii

```sh
x dbnomics series --observations ECB CIS A.S0.N.F_CEC_CGG_D0.F
```

## Użycie

```sh
x dbnomics series [FLAGS] <#1> <#2> <#3>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Kod dostawcy |
| `#2` | Kod zestawu danych |
| `#3` | Kod szeregu (opcjonalnie) |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--observations` | Zwracaj obserwacje |
| `--facets` | Zwracaj fasety wymiarów |
| `--no-metadata` | Nie zwracaj metadanych |
| `--format` | Format wyjścia (json, csv) |
| `--align-periods` | Wyrównaj okresy we wszystkich szeregach |
| `--dimensions` | Obiekt JSON filtra wymiarów |
| `--q` | Zapytanie wyszukiwania pełnotekstowego |
| `--limit` | Liczba elementów do zwrócenia (maks. 1000) |
| `--offset` | Liczba elementów do pominięcia |
