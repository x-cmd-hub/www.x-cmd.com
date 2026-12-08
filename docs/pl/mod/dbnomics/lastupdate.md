---
url: /pl/mod/dbnomics/lastupdate.md
---
# x dbnomics lastupdate

Wypisz ostatnio zaktualizowane zbiory danych i dostawców

## Przykłady

Przykład: wypisz ostatnie aktualizacje

```sh
x dbnomics lastupdate
```

Przykład: ogranicz do 50 zestawów danych

```sh
x dbnomics lastupdate --datasets-limit 50
```

## Użycie

```sh
x dbnomics lastupdate [FLAGS]
```

## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--datasets-limit` | Liczba zestawów danych do zwrócenia (maks. 100) |
| `--datasets-offset` | Liczba zestawów danych do pominięcia |
| `--providers-limit` | Liczba dostawców do zwrócenia (maks. 100) |
| `--providers-offset` | Liczba dostawców do pominięcia |
