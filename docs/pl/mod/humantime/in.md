---
url: /pl/mod/humantime/in.md
---
# x humantime in

Sprawdź, czy podane sekundy mieszczą się w określonym zakresie czasu

## Przykłady

Przykład: czy 240 s mieści się w 5 m? (tak, zwraca 0)

```sh
x humantime in 5m 240
```

Przykład: zbiorczo sprawdzić kilka sekund w ciągu 1 godziny

```sh
x humantime in 1h 3600 1800 900
```

## Użycie

```sh
x humantime in <#1> <#n>
```

## Argumenty

| Argument | Opis |
| ------- | ------- |
| `#1` | Zakres czasu (np. 5m, 1h, 1d) |
| `#n` | Sekundy do sprawdzenia (dopuszczalnie wiele, wszystkie muszą przejść) |
