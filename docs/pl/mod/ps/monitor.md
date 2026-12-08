---
url: /pl/mod/ps/monitor.md
---
# x ps monitor

Odpytuje co sekundę wykorzystanie CPU/pamięci pojedynczego PID, a na koncu wypisuje podsumowanie YAML z min/max/avg dla cpu, rss_kb, threads oraz (w Linuksie) children. Domyślna liczba próbek to 5; -c 0 oznacza działanie do przerwania Ctrl-C lub zakończenia procesu.

## Przykłady

Przykład: monitoruj PID 1234, domyślnie 5 próbek

```sh
x ps monitor 1234
```

Przykład: 60 próbek (około 1 minuty)

```sh
x ps monitor --count 60 1234
```

Przykład: uruchamiaj w sposób ciągły, zakończ klawiszami Ctrl-C

```sh
x ps monitor --count 0 1234
```

## Użycie

```sh
x ps monitor <#1>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | identyfikator procesu docelowego |
