---
url: /mod/ip/map.md
---
# x ip map

Discover ip address using ICMP ping and tcping (default for port 22, 80)

## Examples

Scan 192.168.1.0/24 for active hosts using ICMP

```sh
x ip map   192.168.1.0/24
```

Scan 192.168.1.0/24 and 192.168.3.11 for active hosts using ICMP

```sh
x ip map   192.168.1.0/24 192.168.3.11
```

Scan 192.168.1.1-255 for active hosts using ICMP.

```sh
x ip map   192.168.1.{1..255}
```

Scan 192.168.1-255.1 for active hosts using ICMP

```sh
x ip map   192.168.{1..255}.1
```

Scan 192.168.1.1-255 for active hosts using ICMP and TCP port 80.

```sh
x ip map -s icmp,80 192.168.1.{1..255}
```

Scan 192.168.1.0/24 for active hosts using ICMP

```sh
x ip iter  192.168.1.0/24 | x ip map -
```

## Usage

```sh
x ip map
```