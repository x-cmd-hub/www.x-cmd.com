---
url: /pl/mod/nets.md
---
# x nets

nets to rozszerzony moduł zaprojektowany dla polecenia `netstat`, mający zapewnić bardziej intuicyjny sposób wyświetlania statystyk sieciowych.

Obsługuje tryb interaktywny, różne formaty wyjścia oraz elastyczne filtrowanie, co znacząco upraszcza przeglądanie i analizę stanu sieci.

## Przykłady

Uruchom tryb interaktywny i wybierz tabelę do wyświetlenia, równoważne 'x nets view'

```sh
x nets
```

Zaktualizuj dane we wszystkich tabelach

```sh
x nets update
```

Wyświetl informacje o tabeli 'internet' (połączenia TCP/UDP)

```sh
x nets view internet
```

Wyjście informacji o tabeli 'route' w formacie TSV

```sh
x nets view --tsv route
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x nets view](/pl/mod/nets/view.md) | Wyświetla szczegółowe informacje o wskazanej tabeli, obsługując wybór interaktywny lub bezpośrednie podanie nazwy tabeli |
| [x nets update](/pl/mod/nets/update.md) | Zaktualizuj dane we wszystkich tabelach |
| [x nets ls](/pl/mod/nets/ls.md) | Wypisz wszystkie dostępne tabele |
