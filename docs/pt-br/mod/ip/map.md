---
url: /pt-br/mod/ip/map.md
---
# x ip map

Descobrir endereços IP usando ICMP ping e tcping (padrão para as portas 22 e 80)

## Exemplo

  Escaneia 192.168.1.0/24 em busca de hosts ativos usando ICMP

```sh
x ip map   192.168.1.0/24
```

  Escaneia 192.168.1.0/24 e 192.168.3.11 em busca de hosts ativos usando ICMP

```sh
x ip map   192.168.1.0/24 192.168.3.11
```

Escaneia 192.168.1.1-255 em busca de hosts ativos usando ICMP.

```sh
x ip map   192.168.1.{1..255}
```

Escaneia 192.168.1-255.1 em busca de hosts ativos usando ICMP

```sh
x ip map   192.168.{1..255}.1
```

Escaneia 192.168.1.1-255 em busca de hosts ativos usando ICMP e a porta TCP 80.

```sh
x ip map -s icmp,80 192.168.1.{1..255}
```

  Escaneia 192.168.1.0/24 em busca de hosts ativos usando ICMP

```sh
x ip iter  192.168.1.0/24 | x ip map -
```

## Uso

```sh
x ip map
```