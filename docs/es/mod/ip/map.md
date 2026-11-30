---
url: /es/mod/ip/map.md
---
# x ip map

Descubrir direcciones IP usando ping ICMP y tcping (por defecto para los puertos 22 y 80)

## Ejemplos

  Escanear 192.168.1.0/24 en busca de hosts activos mediante ICMP

```sh
x ip map   192.168.1.0/24
```

  Escanear 192.168.1.0/24 y 192.168.3.11 en busca de hosts activos mediante ICMP

```sh
x ip map   192.168.1.0/24 192.168.3.11
```

Escanear 192.168.1.1-255 en busca de hosts activos mediante ICMP.

```sh
x ip map   192.168.1.{1..255}
```

Escanear 192.168.1-255.1 en busca de hosts activos mediante ICMP

```sh
x ip map   192.168.{1..255}.1
```

Escanear 192.168.1.1-255 en busca de hosts activos mediante ICMP y el puerto TCP 80.

```sh
x ip map -s icmp,80 192.168.1.{1..255}
```

  Escanear 192.168.1.0/24 en busca de hosts activos mediante ICMP

```sh
x ip iter  192.168.1.0/24 | x ip map -
```

## Uso

```sh
x ip map
```