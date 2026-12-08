---
url: /pl/mod/ossinsight/trend.md
---
# x ossinsight trend

Pobierz popularne repozytoria

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x ossinsight trend ls](#x-ossinsight-trend-ls) | Wypisz popularne repozytoria |


### x ossinsight trend ls

Wypisz popularne repozytoria


- **Przykłady**:

Wypisz popularne repozytoria (domyślna tabela interaktywna)

```sh
x ossinsight trend ls
```

Pobierz popularne repozytoria za 7 dni

```sh
x ossinsight trend ls --period 7d
```

Pobierz popularne repozytoria za 30 dni

```sh
x ossinsight trend ls --period 30d
```

Filtruj według języka Python

```sh
x ossinsight trend ls --language python
```

Wypisz popularne repozytoria w formacie CSV

```sh
x ossinsight trend ls --csv
```

Wypisz popularne repozytoria w formacie JSON

```sh
x ossinsight trend ls --json
```

Pobierz drugą stronę popularnych repozytoriów

```sh
x ossinsight trend ls --page 2
```

- **Użycie**:

```sh
x ossinsight trend ls
```