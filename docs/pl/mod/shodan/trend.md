---
url: /pl/mod/shodan/trend.md
---
# x shodan trend

Shodan Trends przedstawia miesięczny podział historycznych wyników Shodan

## Przykłady

Wypisz wszystkie filtry użyteczne przy wyszukiwaniu

```sh
x shodan trend filter
```

Zwraca listę faset, których można użyć do uzyskania rozkładu najwyższych wartości właściwości.

```sh
x shodan trend facets
```

Pobierz liczbę wyszukiwań miesięcznie z kryterium wyszukiwania port 22

```sh
x shodan trend search port:22
```

Usando a busca do Shodan Trends, encontre o uso de produtos Nginx em países específicos

```sh
x shodan trend search -- product:nginx country
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x shodan trend search](#x-shodan-trend-search) | Shodan Trends zapewnia miesięczny rozkład historycznych wyników Shodan |


### x shodan trend search

Shodan Trends zapewnia miesięczny rozkład historycznych wyników Shodan


- **Użycie**:

```sh
x shodan trend search [OPTIONS] [SUB_COMMAND]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--` |  |  |


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x shodan trend search filter](#x-shodan-trend-search-filter) | Wypisz wszystkie filtry użyteczne przy wyszukiwaniu |
| [x shodan trend search facets](#x-shodan-trend-search-facets) | Zwraca listę faset, których można użyć do uzyskania rozkładu najwyższych wartości właściwości. |


### x shodan trend search filter

Wypisz wszystkie filtry użyteczne przy wyszukiwaniu


- **Użycie**:

```sh
x shodan trend search filter [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--json` | Wyświetl surowe dane JSON |


### x shodan trend search facets

Zwraca listę faset, których można użyć do uzyskania rozkładu najwyższych wartości właściwości.


- **Użycie**:

```sh
x shodan trend search facets [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--json` | Wyświetl surowe dane JSON |
