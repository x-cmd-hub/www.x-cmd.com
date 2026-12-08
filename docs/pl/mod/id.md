---
url: /pl/mod/id.md
---
# x id

Ulepszone polecenie `id` z kolorowym, uporządkowanym wyjściem.

Wyświetla UID, GID i członkostwo w grupach w czytelnym formacie.

Wyjście jest uporządkowane, aby ułatwić prezentację i filtrowanie przez grep.



Automatycznie wykrywa TTY i wyłącza kolory przy przekierowaniu wyjścia.

Dla nieznanych opcji wraca do natywnego polecenia `id`.


::: tip Pola wyjścia:
- uid: Identyfikator i nazwa użytkownika
- gid: Identyfikator i nazwa grupy głównej
- groups: Wszystkie grupy dodatkowe
:::


## Przykłady

Wyświetl UID, GID i grupy bieżącego użytkownika (kolorowo)

```sh
x id
```

Wyświetl tożsamość wskazanego użytkownika

```sh
x id root
```

Wykonaj natywne polecenie id z argumentami

```sh
x id --exec -u
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x id cat](/pl/mod/id/cat.md) | Wyświetl sformatowaną tożsamość użytkownika (domyślnie) |
| [x id uid](/pl/mod/id/uid.md) | Pokaż tylko numeryczny UID |
| [x id uid_](/pl/mod/id/uid_.md) | Pokaż wynik UID w zmiennej x_ |
| [x id gid](/pl/mod/id/gid.md) | Pokaż tylko numeryczny GID |
| [x id gid_](/pl/mod/id/gid_.md) | Pokaż wynik GID w zmiennej x_ |
