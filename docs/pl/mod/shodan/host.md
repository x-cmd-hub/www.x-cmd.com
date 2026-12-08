---
url: /pl/mod/shodan/host.md
---
# x shodan host

Przeglądanie i wyszukiwanie informacji o domenie

## Przykłady

Użyj Shodan, aby pobrać niektóre dane dotyczące Apple. (Domyślnie jest to plik x_shodan_data.json.)

```sh
x shodan download --limit 10 apple
```

Wyodrębnij informacje o portach z pobranych danych i wyświetl wyniki w formacie CSV.

```sh
x shodan host csv -f x_shodan_data.json port
```

Wypisz informacje o podanym hoście (8.8.8.8) za pomocą narzędzia Shodan

```sh
x shodan host ls 8.8.8.8
```

Użyj Shodan, aby wyszukać baidu.com i przefiltrować wyniki według fasety (wymiaru) "80"

```sh
x shodan search --facet 80 baidu.com
```

zwraca łączną liczbę wyników

```sh
x shodan host count google.com
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x shodan host ls](#x-shodan-host-ls) | Interaktywny interfejs użytkownika do przeglądania informacji |
| [x shodan host ll](#x-shodan-host-ll) | Tabela terminala do przeglądania informacji |
| [x shodan host csv](#x-shodan-host-csv) | Konwertuj dane JSON do formatu CSV i wyodrębnij istotne informacje |
| [x shodan host count](#x-shodan-host-count) | zwraca łączną liczbę wyników |
| [x shodan host search](#x-shodan-host-search) | Szukaj hosta w Shodan |
| [x shodan host download](#x-shodan-host-download) | Pobierz wyniki wyszukiwania i zapisz je w pliku JSON |


### x shodan host ls

Interaktywny interfejs użytkownika do przeglądania informacji


- **Użycie**:

```sh
x shodan host ls
```

### x shodan host ll

Tabela terminala do przeglądania informacji


- **Użycie**:

```sh
x shodan host ll
```

### x shodan host csv

Konwertuj dane JSON do formatu CSV i wyodrębnij istotne informacje


- **Użycie**:

```sh
x shodan host csv [OPTIONS]
```

- **Opcje**:


| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `-f`, `--filename` |  | ścieżka do pliku JSON lub do pliku skompresowanego |


### x shodan host count

zwraca łączną liczbę wyników


- **Użycie**:

```sh
x shodan host count
```

### x shodan host search

Szukaj hosta w Shodan


- **Użycie**:

```sh
x shodan host search [FLAGS] [SUB_COMMAND] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | zapytanie wyszukiwania Shodan |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--facet` | Lista właściwości oddzielonych przecinkami, dla których mają zostać wyświetlone informacje zbiorcze |


- **Podpolecenia**:


| Nazwa | Opis |
| ------- | ------- |
| [x shodan host search facet](#x-shodan-host-search-facet) | Wypisz wszystkie fasety wyszukiwania |
| [x shodan host search filter](#x-shodan-host-search-filter) | Wypisz wszystkie opcje filtrowania dostępne podczas wyszukiwania |


### x shodan host search facet

Wypisz wszystkie fasety wyszukiwania


- **Użycie**:

```sh
x shodan host search facet
```

### x shodan host search filter

Wypisz wszystkie opcje filtrowania dostępne podczas wyszukiwania


- **Użycie**:

```sh
x shodan host search filter
```

### x shodan host download

Pobierz wyniki wyszukiwania i zapisz je w pliku JSON


- **Użycie**:

```sh
x shodan host download [FLAGS] <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | zapytanie wyszukiwania |


- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--limit` | Maksymalna liczba elementów do pobrania. |
| `--all` | Pobierz wszystko |
| `--file` | Nazwa pliku |
