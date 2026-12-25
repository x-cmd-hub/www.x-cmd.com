---
url: /pt-pt/mod/ip/map.md
---
# x ip map

Descobrir endereços IP usando ICMP ping e tcping (por predefinição nas portas 22 e 80)

## Exemplos

  Analisa 192.168.1.0/24 à procura de hosts ativos usando ICMP

```sh
x ip map   192.168.1.0/24
```

  Analisa 192.168.1.0/24 e 192.168.3.11 à procura de hosts ativos usando ICMP

```sh
x ip map   192.168.1.0/24 192.168.3.11
```

Analisa 192.168.1.1-255 à procura de hosts ativos usando ICMP.

```sh
x ip map   192.168.1.{1..255}
```

Analisa 192.168.1-255.1 à procura de hosts ativos usando ICMP

```sh
x ip map   192.168.{1..255}.1
```

Analisa 192.168.1.1-255 à procura de hosts ativos usando ICMP e a porta TCP 80.

```sh
x ip map -s icmp,80 192.168.1.{1..255}
```

  Analisa 192.168.1.0/24 à procura de hosts ativos usando ICMP

```sh
x ip iter  192.168.1.0/24 | x ip map -
```

## Utilização

```sh
x ip map
```