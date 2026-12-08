---
url: /pl/mod/rfc.md
---
# x rfc

Dokumenty RFC obejmują szeroki zakres protokołów, procedur, procesów i pojęć związanych z Internetem i stanowią główny zbiór dokumentów dotyczących standardów i praktyk internetowych.

## Przykłady

Domyślne wyjście przy przekierowaniu to TSV — można go wprost przekazać do grep/awk itd.

```sh
x rfc ls
```

Wygeneruj CSV do importu w Excel/pandas

```sh
x rfc ls --csv
```

Przeglądaj dokumenty RFC w interaktywnym TUI

```sh
x rfc ls --app
```

Wyświetl zawartość dokumentu RFC 1003

```sh
x rfc txt 1003
```

Szukaj csv w witrynie RFC

```sh
x rfc : csv
```

Wyszukiwanie protokołu HTTP wspomagane przez AI

```sh
x rfc :: http protocol
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x rfc ls](/pl/mod/rfc/ls.md) | Wypisz wszystkie dokumenty RFC |
| [x rfc txt](/pl/mod/rfc/txt.md) | Wyświetl dokumentację RFC |
| [x rfc ddgo](/pl/mod/rfc/ddgo.md) | Szukaj określonej treści w witrynie RFC |
| [x rfc ddgoai](/pl/mod/rfc/ddgoai.md) | Szukaj konkretnej treści w witrynie RFC i podsumuj ją za pomocą AI |
