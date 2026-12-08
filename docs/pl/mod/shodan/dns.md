---
url: /pl/mod/shodan/dns.md
---
# x shodan dns

Przeglądanie DNS

## Przykłady

Pobierz wszystkie subdomeny i inne wpisy DNS dla shodan.io

```sh
x shodan dns domain shodan.io
```

Znajdź nazwy hostów zdefiniowane na liście adresów IP dla 8.8.8.8

```sh
x shodan dns rev 8.8.8.8
```

Znajdź adresy IP dla podanych nazw hostów google.com i facebook.com

```sh
x shodan dns res google.com facebook.com
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x shodan dns domain](#x-shodan-dns-domain) | Pobierz wszystkie subdomeny i inne wpisy DNS dla podanej domeny. Wykorzystuje 1 kredyt zapytania na wyszukiwanie. |
| [x shodan dns resolve](#x-shodan-dns-resolve) | Wyszukaj adresy IP dla podanej listy nazw hostów |
| [x shodan dns reverse](#x-shodan-dns-reverse) | Wyszukaj nazwy hostów zdefiniowane dla podanej listy adresów IP |


### x shodan dns domain

Pobierz wszystkie subdomeny i inne wpisy DNS dla podanej domeny. Wykorzystuje 1 kredyt zapytania na wyszukiwanie.


- **Użycie**:

```sh
x shodan dns domain|d <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Podaj domenę |


### x shodan dns resolve

Wyszukaj adresy IP dla podanej listy nazw hostów


- **Użycie**:

```sh
x shodan dns resolve|res <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Podaj jedną lub więcej nazw hostów (np. google.com facebook.com) |


### x shodan dns reverse

Wyszukaj nazwy hostów zdefiniowane dla podanej listy adresów IP


- **Użycie**:

```sh
x shodan dns reverse|rev <#1>
```

- **Argumenty**:


| Argument | Opis |
| ------- | ------- |
| `#1` | Podaj jeden lub więcej adresów IP (np. 8.8.8.8 1.1.1.1) |
