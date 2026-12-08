---
url: /pl/mod/nets/view.md
---
# x nets view

Wyświetla szczegółowe informacje o wskazanej tabeli, obsługując wybór interaktywny lub bezpośrednie podanie nazwy tabeli

## Przykłady

Uruchom tryb interaktywny i wybierz tabelę do wyświetlenia

```sh
x nets view
```

Wyświetl informacje o tabeli 'internet' (połączenia TCP/UDP)

```sh
x nets view internet
```

Wyjście informacji o tabeli 'route' w formacie TSV

```sh
x nets view --tsv route
```

## Użycie

```sh
x nets view|v <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | nazwa tabeli |
