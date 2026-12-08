---
url: /pl/mod/ccal/around.md
---
# x ccal around

Wyświetl ±7 dni wokół wskazanej daty (łącznie 15 dni) z danymi kalendarza dla każdego dnia.



Dostarczane dane: data, data lunarzna, jianchu (值星), dzień tygodnia, jieqi, xiuxi (休/工), yi (宜), ji (忌), święto


::: tip
TTY wypisuje tabelę / Pipe wypisuje TSV
:::


## Użycie

```sh
x ccal around [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Data (RRRR-MM-DD, domyślnie dzisiaj) |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--yml` | Wyjście w formacie listy YML. Każdy element zaczyna się od '- ', tworząc poprawną listę YAML. |
| `--tsv` | Wyjście w formacie TSV (wartości oddzielone tabulatorami) |
| `--csv` | Wyjście w formacie CSV (wartości oddzielone przecinkami) |
| `--tty` | Wymuś tryb TTY (wyjście tabelaryczne) |
