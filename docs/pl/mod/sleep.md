---
url: /pl/mod/sleep.md
---
# x sleep

Wstrzymuje wykonanie na określony czas lub planuje zadania okresowe.

Obsługuje czytelne formaty czasu, takie jak 1s, 1m, 1h, 1d.

Zapewnia także beacon do okresowego wypisywania znaczników czasu oraz schd do planowanego uruchamiania poleceń.


::: tip Formaty czasu: s (sekundy), m (minuty), h (godziny), d (dni)
Przykłady: 30s, 5m, 2h, 1d
:::


## Przykłady

Przykład: pauza na 5 sekund

```sh
x sleep 5s
```

Przykład: pauza na 30 sekund

```sh
x sleep 30s
```

Przykład: pauza na 1 minutę

```sh
x sleep 1m
```

Przykład: pauza na 1 minutę, następnie uruchomienie polecenia

```sh
x sleep 1m echo "Hello"
```

Przykład: pauza na 5 minut

```sh
x sleep 5m
```

Przykład: pauza na 1 godzinę

```sh
x sleep 1h
```

Przykład: pauza na 2 godziny

```sh
x sleep 2h
```

Przykład: pauza na 1 dzień

```sh
x sleep 1d
```

Przykład: pauza na czas złożony (1 godzina 30 minut)

```sh
x sleep 1h 30m
```

Przykład: wypisywanie znacznika czasu co 5 sekund (pętla nieskończona)

```sh
x sleep beacon
```

Przykład: wypisywanie znacznika czasu co sekundę

```sh
x sleep beacon 1s
```

Przykład: wypisywanie znacznika czasu co 10 sekund

```sh
x sleep beacon 10s
```

Przykład: wypisywanie znacznika czasu co minutę

```sh
x sleep beacon 1m
```

Przykład: uruchamiaj polecenie co 5 sekund (w nieskończoność)

```sh
x sleep schd -i 5s echo "tick"
```

Przykład: uruchamiaj polecenie co 5 sekund, łącznie 10 razy

```sh
x sleep schd -i 5s -n 10 echo "tick"
```

Przykład: uruchamiaj ls co minutę (w nieskończoność)

```sh
x sleep schd -i 1m -- ls -la
```

Przykład: uruchamiaj testy co 10 sekund, łącznie 5 razy

```sh
x sleep schd -i 10s -n 5 -- make test
```

Przykład: uruchamiaj skrypt kopii zapasowej co godzinę

```sh
x sleep schd -i 1h -- backup.sh
```

Przykład: pauza, a następnie połączenie z innym poleceniem

```sh
x sleep 5s && echo "Done"
```

Przykład: użycie w pętli z licznikiem

```sh
for i in 1 2 3; do x sleep 1s; echo $i; done
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x sleep beacon](/pl/mod/sleep/beacon.md) | Okresowo wypisuje znaczniki czasu (pętla nieskończona, zakończ przez Ctrl-C) |
| [x sleep schd](/pl/mod/sleep/schd.md) | Planuje uruchamianie poleceń w podanym interwale |
