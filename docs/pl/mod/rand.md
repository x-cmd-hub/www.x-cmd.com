---
url: /pl/mod/rand.md
---
# x rand

Generuj losowe dane, takie jak UUID, liczby całkowite, zmiennoprzecinekowe, ciągi znaków, adresy e-mail, adresy IP itp.

## Przykłady

Przykład: wygeneruj losową liczbę całkowitą z zakresu 0-32767

```sh
x rand
```

Przykład: wygeneruj losową liczbę całkowitą z zakresu 0-32767

```sh
x rand int
```

Przykład: wygeneruj losową liczbę całkowitą z zakresu 1-100

```sh
x rand int 1 100
```

Przykład: wygeneruj losową liczbę zmiennoprzecinkową z zakresu 0-100 z 4 miejscami po przecinku

```sh
x rand float 0 100 4
```

Przykład: wygeneruj 6 losowych cyfr

```sh
x rand digit 6
```

Przykład: wygeneruj UUID

```sh
x rand uuid
```

Przykład: wygeneruj unikalny identyfikator w formacie UUIDv7

```sh
x rand uuidv7
```

Przykład: wygeneruj losowy ciąg znaków o długości 16

```sh
x rand string 16
```

Przykład: wygeneruj 5 losowych ciągów znaków o długości 8

```sh
x rand string 8 5
```

Przykład: wygeneruj losowy ciąg liter o długości 10

```sh
x rand alpha 10
```

Przykład: wygeneruj losowy ciąg alfanumeryczny o długości 12

```sh
x rand alphanum 12
```

Przykład: wygeneruj 8 losowych małych liter

```sh
x rand lower 8
```

Przykład: wygeneruj 8 losowych wielkich liter

```sh
x rand upper 8
```

Przykład: wygeneruj losowy adres e-mail

```sh
x rand email
```

Przykład: wygeneruj 5 losowych adresów e-mail

```sh
x rand email 5
```

Przykład: wygeneruj losowy adres IP

```sh
x rand ip
```

Przykład: wygeneruj 10 losowych adresów IP

```sh
x rand ip 10
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x rand uuid](/pl/mod/rand/uuid.md) | Wygeneruj UUID (uniwersalny unikalny identyfikator) |
| [x rand uuidv7](/pl/mod/rand/uuidv7.md) | Wygeneruj unikalny identyfikator w formacie UUIDv7 |
| [x rand int](/pl/mod/rand/int.md) | Wygeneruj losową liczbę całkowitą w podanym zakresie |
| [x rand float](/pl/mod/rand/float.md) | Wygeneruj losową liczbę zmiennoprzecinkową w podanym zakresie |
| [x rand decimal](/pl/mod/rand/decimal.md) | Wygeneruj losową liczbę dziesiętną z zakresu 0-1 |
| [x rand digit](/pl/mod/rand/digit.md) | Wygeneruj losowy ciąg cyfr o podanej długości |
| [x rand string](/pl/mod/rand/string.md) | Wygeneruj losowy ciąg znaków (w tym litery, cyfry i znaki specjalne) |
| [x rand alpha](/pl/mod/rand/alpha.md) | Wygeneruj losowy ciąg liter |
| [x rand alphanum](/pl/mod/rand/alphanum.md) | Wygeneruj losowy ciąg alfanumeryczny |
| [x rand lower](/pl/mod/rand/lower.md) | Wygeneruj losowy ciąg liter małych |
| [x rand upper](/pl/mod/rand/upper.md) | Wygeneruj losowy ciąg liter wielkich |
| [x rand email](/pl/mod/rand/email.md) | Wygeneruj losowy adres e-mail |
| [x rand ip](/pl/mod/rand/ip.md) | Wygeneruj losowy adres IPv4 |
