---
url: /de/mod/ip/map.md
---
# x ip map

IP-Adressen mittels ICMP-Ping und tcping (Standard für Port 22, 80) ermitteln

## Beispiele

  192.168.1.0/24 mit ICMP nach aktiven Hosts durchsuchen

```sh
x ip map   192.168.1.0/24
```

  192.168.1.0/24 und 192.168.3.11 mit ICMP nach aktiven Hosts durchsuchen

```sh
x ip map   192.168.1.0/24 192.168.3.11
```

192.168.1.1-255 mit ICMP nach aktiven Hosts durchsuchen.

```sh
x ip map   192.168.1.{1..255}
```

192.168.1-255.1 mit ICMP nach aktiven Hosts durchsuchen

```sh
x ip map   192.168.{1..255}.1
```

192.168.1.1-255 mit ICMP und über TCP-Port 80 nach aktiven Hosts durchsuchen.

```sh
x ip map -s icmp,80 192.168.1.{1..255}
```

  192.168.1.0/24 mit ICMP nach aktiven Hosts durchsuchen

```sh
x ip iter  192.168.1.0/24 | x ip map -
```

## Verwendung

```sh
x ip map
```