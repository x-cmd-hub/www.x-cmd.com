---
url: /pl/mod/ip/map.md
---
# x ip map

Wykrywanie adresów IP za pomocą ICMP ping i tcping (domyślnie dla portów 22 i 80)

## Przykłady

  Skanuj 192.168.1.0/24 w poszukiwaniu aktywnych hostów za pomocą ICMP

```sh
x ip map   192.168.1.0/24
```

  Skanuj 192.168.1.0/24 i 192.168.3.11 w poszukiwaniu aktywnych hostów za pomocą ICMP

```sh
x ip map   192.168.1.0/24 192.168.3.11
```

Skanuj zakres 192.168.1.1-255 w poszukiwaniu aktywnych hostów za pomocą ICMP

```sh
x ip map   192.168.1.{1..255}
```

Skanuj zakres 192.168.1-255.1 w poszukiwaniu aktywnych hostów za pomocą ICMP

```sh
x ip map   192.168.{1..255}.1
```

Skanuj zakres 192.168.1.1-255 w poszukiwaniu aktywnych hostów za pomocą ICMP i portu TCP 80

```sh
x ip map -s icmp,80 192.168.1.{1..255}
```

  Skanuj 192.168.1.0/24 w poszukiwaniu aktywnych hostów za pomocą ICMP

```sh
x ip iter  192.168.1.0/24 | x ip map -
```

## Użycie

```sh
x ip map
```