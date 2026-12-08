---
url: /pl/mod/stat.md
---
# x stat

Wyświetla informacje o stanie pliku lub systemu plików.

Wyświetla szczegółowe metadane, takie jak uprawnienia, właściciel, rozmiar,

znaczniki czasu i inne atrybuty pliku.

## Przykłady

Przykład: Wyświetl szczegóły wszystkich plików w bieżącej ścieżce za pomocą TUI

```sh
x stat
```

Przykład: Wyświetl szczegółowy stan pliku file.txt

```sh
x stat file.txt
```

Przykład: Wyświetl stan systemu plików katalogu głównego

```sh
x stat -f /
```

Przykład: Wyjście stanu pliku w formacie JSON

```sh
x stat -j file.txt
```

Przykład: Uruchom interaktywny interfejs do przeglądania stanu plików

```sh
x stat --app
```

## Użycie

```sh
x stat <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | plik |
