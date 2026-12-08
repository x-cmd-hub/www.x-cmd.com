---
url: /pl/mod/shodan/query.md
---
# x shodan query

Wyszukiwanie z zapytaniem

## Przykłady

Lista dostępnych warunków zapytania wyszukiwania

```sh
x shodan query ls
```

Lista najpopularniejszych tagów

```sh
x shodan query tag
```

Szukaj zapytań powiązanych z 80

```sh
x shodan query search 80
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x shodan query ls](#x-shodan-query-ls) | Lista dostępnych warunków zapytania wyszukiwania |
| [x shodan query search](#x-shodan-query-search) | Przeszukaj katalog zapisanych zapytań wyszukiwania |
| [x shodan query tag](#x-shodan-query-tag) | Lista najpopularniejszych tagów |


### x shodan query ls

Lista dostępnych warunków zapytania wyszukiwania


- **Użycie**:

```sh
x shodan query ls [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--json` | wyświetlanie surowych danych JSON |
| `--csv` | wyświetlanie surowych danych CSV |
| `--app` | Wyświetlaj dane z interaktywnym interfejsem użytkownika |


### x shodan query search

Przeszukaj katalog zapisanych zapytań wyszukiwania


- **Użycie**:

```sh
x shodan query search [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--json` | wyświetlanie surowych danych JSON |
| `--csv` | wyświetlanie surowych danych CSV |
| `--app` | Wyświetlaj dane z interaktywnym interfejsem użytkownika |


### x shodan query tag

Lista najpopularniejszych tagów


- **Użycie**:

```sh
x shodan query tag [FLAGS]
```

- **Flagi**:


| Nazwa, skrót | Opis |
| ------- | ------- |
| `--json` | wyświetlanie surowych danych JSON |
| `--csv` | wyświetlanie surowych danych CSV |
| `--app` | Wyświetlaj dane z interaktywnym interfejsem użytkownika |
