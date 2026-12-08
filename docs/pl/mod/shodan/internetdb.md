---
url: /pl/mod/shodan/internetdb.md
---
# x shodan internetdb

Wyszukaj informacje o podanym adresie IP w bazie danych sieci Shodan

## Przykłady

Pobierz informacje o publicznym adresie IP bieżącego hosta

```sh
x shodan idb
```

Pobierz informacje o 8.8.8.8

```sh
x shodan idb 8.8.8.8
```

## Użycie

```sh
x shodan internetdb|idb <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Podaj adres IP. Jeśli adres IP nie zostanie podany, program automatycznie użyje `x shodan ip`, aby uzyskać zewnętrzny adres IP bieżącego hosta i wykonać zapytanie. |
