---
url: /pl/mod/ip/tps.md
---
# x ip tps

Wykrywanie portów za pomocą równoległych żądań tcp

## Przykłady

Skanuj lokalny host w poszukiwaniu otwartych portów w zakresie 1-10000, odpowiednik 'x ip tps'

```sh
x ip tps
```

Skanuj lokalny host w poszukiwaniu otwartych portów w zakresie 1-65535, odpowiednik 'x ip tps'

```sh
x ip tps -a
```

Skanuj bing.com w poszukiwaniu otwartych portów w zakresie 1-10000

```sh
x ip tps bing.com
```

Skanuj lokalny host w poszukiwaniu otwartych portów w zakresie 10000-20000

```sh
x ip tps 127.0.0.1 10000-20000
```

Skanuj lokalny host w poszukiwaniu nieparzystych otwartych portów w zakresie 1-10000, otwartych portów w zakresie 30000-40000 oraz portu 55555

```sh
x ip tps 127.0.0.1 1-10000:2 30000-40000 55555
```

## Użycie

```sh
x ip tps|tcp-portscan [FLAGS]
```

## Flagi

| Nazwa, skrót | Opis |
| ------- | ------- |
| `-a` | Skanuj wszystkie porty (1-65535) |
| `-c` | maksymalna równoległość, domyślnie 10000; to tylko maksymalna równoległość, rzeczywista równoległość wzrasta zależnie od warunków sieci |
| `-t`, `--timeout` | limit czasu, domyślnie 0,5 s dla adresów sieci zewnętrznych i 0,1 s dla adresów sieci wewnętrznych |
| `-r`, `--retry` | liczba ponowień, domyślnie 0 |
