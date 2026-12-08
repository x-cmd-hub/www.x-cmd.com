---
url: /pl/mod/cron/run.md
---
# x cron run

Uruchom demona cron na pierwszym planie (pętla, co minutę sprawdza i uruchamia pasujące zadania)


::: tip
Podczas debugowania pierwszy plan pokazuje wyjście w czasie rzeczywistym; w produkcji użyj x cron service start
:::


## Użycie

```sh
x cron run [OPTIONS]
```

## Opcje

| Nazwa, skrót | Domyślnie | Opis |
| ------- | ------- | ------- |
| `--ns` |  | Określ przestrzeń nazw (domyślnie DEFAULT) |
| `--fp` |  | Określ ścieżkę katalogu listy zadań |
