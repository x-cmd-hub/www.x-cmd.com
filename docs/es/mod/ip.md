---
url: /es/mod/ip.md
---
# x ip

x ip se usa para consultar información de direcciones IP, incluida la dirección IP local y la geolocalización de una dirección IP especificada

## Ejemplos

Listar todas las direcciones IP de esta máquina

```sh
x ip
```

Obtener la geolocalización de la dirección IP actual

```sh
x ip geolite
```

Obtener la geolocalización de la dirección IP 8.8.8.8

```sh
x ip geolite 8.8.8.8
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x ip geolite](/es/mod/ip/geolite.md) | Obtener la geolocalización de una dirección IP mediante el sitio web ipinfo.io |
| [x ip ls](/es/mod/ip/ls.md) | Listar todas las direcciones IP de esta máquina |
| [x ip info](/es/mod/ip/info.md) | Muestra los atributos de clasificación de la dirección IP. |
| [x ip c](/es/mod/ip/c.md) | Muestra la información mediante ifconfig(linux), ipconfig(windows). |
| [x ip a](/es/mod/ip/a.md) | Muestra la información mediante 'ip addr' |
| [x ip cidr](/es/mod/ip/cidr.md) | Muestra la información relacionada con CIDR |
| [x ip iter](/es/mod/ip/iter.md) | Recorre todas las IP de la subred |
| [x ip map](/es/mod/ip/map.md) | Descubrir direcciones IP usando ping ICMP y tcping (por defecto para los puertos 22 y 80) |
| [x ip tps](/es/mod/ip/tps.md) | Descubrir puertos usando solicitudes tcp en paralelo |
