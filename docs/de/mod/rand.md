---
url: /de/mod/rand.md
---
# x rand

Zufallsdaten generieren, darunter UUIDs, Ganzzahlen, Gleitkommazahlen, Zeichenketten, E-Mail-Adressen, IP-Adressen usw.

## Beispiele

Beispiel: Zufallsganzzahl zwischen 0-32767 erzeugen

```sh
x rand
```

Beispiel: Zufallsganzzahl zwischen 0-32767 erzeugen

```sh
x rand int
```

Beispiel: Zufallsganzzahl zwischen 1 und 100 erzeugen

```sh
x rand int 1 100
```

Beispiel: Zufalls-Gleitkommazahl zwischen 0 und 100 mit 4 Nachkommastellen erzeugen

```sh
x rand float 0 100 4
```

Beispiel: 6 Zufallsziffern erzeugen

```sh
x rand digit 6
```

Beispiel: UUID erzeugen

```sh
x rand uuid
```

Beispiel: Eindeutige Kennung im Format UUIDv7 erzeugen

```sh
x rand uuidv7
```

Beispiel: Zufallszeichenkette mit 16 Zeichen erzeugen

```sh
x rand string 16
```

Beispiel: 5 zufällige Zeichenketten mit je 8 Zeichen erzeugen

```sh
x rand string 8 5
```

Beispiel: Zufallszeichenfolge aus Buchstaben mit 10 Zeichen erzeugen

```sh
x rand alpha 10
```

Beispiel: Zufällige alphanumerische Zeichenkette mit 12 Zeichen erzeugen

```sh
x rand alphanum 12
```

Beispiel: 8 zufällige Kleinbuchstaben erzeugen

```sh
x rand lower 8
```

Beispiel: 8 zufällige Großbuchstaben erzeugen

```sh
x rand upper 8
```

Beispiel: Zufällige E-Mail-Adresse erzeugen

```sh
x rand email
```

Beispiel: 5 zufällige E-Mail-Adressen erzeugen

```sh
x rand email 5
```

Beispiel: Zufällige IP-Adresse erzeugen

```sh
x rand ip
```

Beispiel: 10 zufällige IP-Adressen erzeugen

```sh
x rand ip 10
```

## Unterbefehle

| Name | Beschreibung |
| ------- | ------- |
| [x rand uuid](/de/mod/rand/uuid.md) | UUID (Universally Unique Identifier) erzeugen |
| [x rand uuidv7](/de/mod/rand/uuidv7.md) | Eindeutige Kennung im Format UUIDv7 erzeugen |
| [x rand int](/de/mod/rand/int.md) | Zufallsganzzahl im angegebenen Bereich erzeugen |
| [x rand float](/de/mod/rand/float.md) | Zufällige Gleitkommazahl im angegebenen Bereich erzeugen |
| [x rand decimal](/de/mod/rand/decimal.md) | Zufallszahl zwischen 0 und 1 erzeugen |
| [x rand digit](/de/mod/rand/digit.md) | Zufällige Ziffernfolge angegebener Länge erzeugen |
| [x rand string](/de/mod/rand/string.md) | Zufallszeichenkette erzeugen (einschließlich Buchstaben, Ziffern und Sonderzeichen) |
| [x rand alpha](/de/mod/rand/alpha.md) | Zufällige Buchstabenkette erzeugen |
| [x rand alphanum](/de/mod/rand/alphanum.md) | Zufällige alphanumerische Zeichenkette erzeugen |
| [x rand lower](/de/mod/rand/lower.md) | Zufällige Kleinbuchstabenkette erzeugen |
| [x rand upper](/de/mod/rand/upper.md) | Zufällige Großbuchstabenkette erzeugen |
| [x rand email](/de/mod/rand/email.md) | Zufällige E-Mail-Adresse erzeugen |
| [x rand ip](/de/mod/rand/ip.md) | Zufällige IPv4-Adresse erzeugen |
