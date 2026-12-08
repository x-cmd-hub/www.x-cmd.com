---
url: /pl/mod/path.md
---
# x path

Narzędzie wiersza poleceń do zarządzania zmienną PATH

## Przykłady

Przykład: użyj aplikacji interaktywnej, aby wyświetlić katalogi PATH

```sh
x path
```

Przykład: dodaj katalog na początku PATH

```sh
x path unshift /usr/bin
```

Przykład: dodaj katalog na końcu PATH

```sh
x path push /usr/local/bin
```

Przykład: usuń zduplikowane katalogi z PATH

```sh
x path uniq
```

Przykład: usuń katalog /bin z PATH

```sh
x path rm /bin
```

Przykład: usuń ostatni katalog z PATH

```sh
x path pop
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x path ls](/pl/mod/path/ls.md) | Wypisz katalogi plików dodane przez zmienną PATH |
| [x path unshift](/pl/mod/path/unshift.md) | Dodaj nowy katalog na początku zmiennej PATH |
| [x path push](/pl/mod/path/push.md) | Dodaj nowy katalog plików na końcu zmiennej PATH |
| [x path uniq](/pl/mod/path/uniq.md) | Usuń zduplikowane katalogi ze zmiennej PATH |
| [x path pop](/pl/mod/path/pop.md) | Usuń ostatni katalog ze zmiennej PATH |
| [x path rm](/pl/mod/path/rm.md) | Usuń katalog plików dodany przez zmienną PATH |
