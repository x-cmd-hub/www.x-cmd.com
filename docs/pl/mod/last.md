---
url: /pl/mod/last.md
---
# x last

Rozbudowany polecenie `last` z wieloma formatami wyjścia i filtrowaniem.

Wyświetla zapisy logowania i wylogowania, restarty systemu oraz czas trwania sesji.

Obsługuje formaty CSV, JSON, interaktywny interfejs i widok drzewa.



W trybie TTY opcje --all i --login korzystają z interaktywnego selektora ułatwiającego wybór.

## Przykłady

Widok interaktywny (domyślnie TTY) / format CSV (potokowo)

```sh
x last
```

Wyświetl wpisy logowania w formacie JSON

```sh
x last --json
```

Wyświetl wpisy logowania w formacie CSV

```sh
x last --csv
```

Pokaż tylko wpisy o restarcie systemu

```sh
x last --reboot
```

Widok drzewa wpisów logowania (pogrupowanych według restartów)

```sh
x last --tree
```

Pokaż tylko wpisy logowania użytkowników (wyklucz restarty)

```sh
x last --login
```

## Użycie

```sh
x last
```