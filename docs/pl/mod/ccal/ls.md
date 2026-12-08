---
url: /pl/mod/ccal/ls.md
---
# x ccal ls

Wypisz dane kalendarza w różnych formatach (widok dnia/tygodnia/miesiąca/roku).



Dostarczane dane:
- Widok dnia/miesiąca: data, data lunarzna, jianchu (值星), dzień tygodnia, jieqi, xiuxi (休/工), yi (宜), ji (忌), święto
- Podsumowanie miesiąca: rok_miesiąc, lista jieqi, tiaoxiu_xiu (wolne), tiaoxiu_gong (praca)
- Widok roku: rok, xuanyuan, znak zodiaku, miesiące przestępne, chunjie, qingming, duanwu, zhongqiu


::: tip
TTY wypisuje tabelę / Pipe wypisuje TSV
:::


## Użycie

```sh
x ccal ls [FLAGS] <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Data (RRRR-MM-DD), miesiąc (RRRR-MM) lub rok (RRRR). Domyślnie bieżący miesiąc. |


## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `--yml` | Wyjście w formacie listy YML. Każdy element zaczyna się od '- ', tworząc poprawną listę YAML. |
| `--tsv` | Wyjście w formacie TSV (wartości oddzielone tabulatorami) |
| `--csv` | Wyjście w formacie CSV (wartości oddzielone przecinkami) |
| `--tty` | Wymuś tryb TTY (wyjście tabelaryczne) |
