---
url: /pl/mod/dbnomics/index.md
---
# x dbnomics index

Generuj i przeszukuj lokalny indeks zbiorów danych

## Przykłady

Przykład: pobierz pełny indeks zbiorów danych ze zdalnego źródła

```sh
x dbnomics index generate
```

Przykład: wypisz wszystkie zindeksowane zbiory danych

```sh
x dbnomics index ls
```

Przykład: wyszukaj zbiory danych zawierające GDP

```sh
x dbnomics index ls GDP
```

Przykład: filtruj zbiory danych Eurostat przy użyciu grep

```sh
x dbnomics index ls | grep Eurostat | head -20
```

## Użycie

```sh
x dbnomics index
```