---
url: /pl/mod/ip.md
---
# x ip

x ip służy do odpytywania informacji o adresie IP, w tym lokalnego adresu IP i geolokalizacji wskazanego adresu IP

## Przykłady

Wypisz wszystkie adresy IP tego komputera

```sh
x ip
```

Uzyskaj geolokalizację bieżącego adresu IP

```sh
x ip geolite
```

Uzyskaj geolokalizację adresu IP 8.8.8.8

```sh
x ip geolite 8.8.8.8
```

## Podpolecenia

| Nazwa | Opis |
| ------- | ------- |
| [x ip geolite](/pl/mod/ip/geolite.md) | Uzyskaj geolokalizację adresu IP za pomocą strony ipinfo.io |
| [x ip ls](/pl/mod/ip/ls.md) | Wypisz wszystkie adresy IP tego komputera |
| [x ip info](/pl/mod/ip/info.md) | Wyświetla atrybuty klasyfikacji adresu IP. |
| [x ip c](/pl/mod/ip/c.md) | Wyświetlanie informacji za pomocą ifconfig(linux), ipconfig(windows). |
| [x ip a](/pl/mod/ip/a.md) | Wyświetlanie informacji za pomocą 'ip addr' |
| [x ip cidr](/pl/mod/ip/cidr.md) | Wyświetlanie informacji związanych z CIDR |
| [x ip iter](/pl/mod/ip/iter.md) | Przeiteruj po wszystkich adresach IP w podsieci |
| [x ip map](/pl/mod/ip/map.md) | Wykrywanie adresów IP za pomocą ICMP ping i tcping (domyślnie dla portów 22 i 80) |
| [x ip tps](/pl/mod/ip/tps.md) | Wykrywanie portów za pomocą równoległych żądań tcp |
