---
url: /pl/mod/shodan/cpe.md
---
# x shodan cpe

Pobierz słownik CPE 2.3 na podstawie określonego produktu

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x shodan cpe search](#x-shodan-cpe-search) | Pobierz słownik CPE 2.3 dla określonego produktu |
| [x shodan cpe count](#x-shodan-cpe-count) | Pokaż liczbę kwalifikujących się pozycji |


### x shodan cpe search

Pobierz słownik CPE 2.3 dla określonego produktu


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x shodan cpe search --product](#x-shodan-cpe-search-product) | Nazwa produktu do pobierania informacji o CVE. |
| [x shodan cpe search --skip](#x-shodan-cpe-search-skip) | Liczba CVE do pominięcia w zbiorze wyników. (Domyślnie 0) |
| [x shodan cpe search --limit](#x-shodan-cpe-search-limit) | Maksymalna liczba CVE zwracanych w jednym zapytaniu (domyślnie 1000) |


### x shodan cpe search --product

Nazwa produktu do pobierania informacji o CVE.


- **Użycie**:

```sh
x shodan cpe search --product <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa produktu |


### x shodan cpe search --skip

Liczba CVE do pominięcia w zbiorze wyników. (Domyślnie 0)


- **Użycie**:

```sh
x shodan cpe search --skip <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Liczba |


### x shodan cpe search --limit

Maksymalna liczba CVE zwracanych w jednym zapytaniu (domyślnie 1000)


- **Użycie**:

```sh
x shodan cpe search --limit <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Liczba |


### x shodan cpe count

Pokaż liczbę kwalifikujących się pozycji


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x shodan cpe count --product](#x-shodan-cpe-count-product) | Nazwa produktu do pobierania informacji o CVE. |


### x shodan cpe count --product

Nazwa produktu do pobierania informacji o CVE.


- **Użycie**:

```sh
x shodan cpe count --product <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Nazwa produktu |
