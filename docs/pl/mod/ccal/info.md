---
url: /pl/mod/ccal/info.md
---
# x ccal info

Wyświetl szczegółowe informacje o kalendarzu dla wskazanej daty, domyślnie dzisiaj.



Dostarczane pola: data, data lunarzna, długość miesiąca księżycowego, jianchu (值星), dzień tygodnia,

bazi (干支), jieqi (节气), jieqi_next, święto, xiuxi (休/工), yi (宜), ji (忌)


::: tip
TTY wypisuje kolorowy kalendarz / Pipe wypisuje YML
:::


## Użycie

```sh
x ccal info [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Data (RRRR-MM-DD, domyślnie dzisiaj) |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--yml` | Wyjście w formacie YML (klucz: wartość). Idealne do parsowania przez AI z potoku. |
| `--tsv` | Wyjście w formacie TSV (wartości oddzielone tabulatorami) |
| `--csv` | Wyjście w formacie CSV (wartości oddzielone przecinkami) |
| `--tty` | Wymuś tryb TTY (wyjście kolorowego kalendarza) |
