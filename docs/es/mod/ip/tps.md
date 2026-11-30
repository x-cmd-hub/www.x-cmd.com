---
url: /es/mod/ip/tps.md
---
# x ip tps

Descubrir puertos usando solicitudes tcp en paralelo

## Ejemplos

Escanear el host local en busca de puertos abiertos en el rango 1-10000, equivalente a 'x ip tps'

```sh
x ip tps
```

Escanear el host local en busca de puertos abiertos en el rango 1-65535, equivalente a 'x ip tps'

```sh
x ip tps -a
```

Escanear bing.com en busca de puertos abiertos en el rango 1-10000

```sh
x ip tps bing.com
```

Escanear el host local en busca de puertos abiertos en el rango 10000-20000

```sh
x ip tps 127.0.0.1 10000-20000
```

Escanear el host local en busca de puertos abiertos impares en el rango 1-10000, puertos abiertos en el rango 30000-40000 y el puerto 55555.

```sh
x ip tps 127.0.0.1 1-10000:2 30000-40000 55555
```

## Uso

```sh
x ip tps|tcp-portscan [FLAGS]
```

## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-a` | Escanear todos los puertos (1-65535) |
| `-c` | concurrencia máxima, por defecto 10000; esta es solo la concurrencia máxima, la concurrencia real aumentará según las condiciones de la red |
| `-t`, `--timeout` | tiempo de espera, por defecto 0.5s para direcciones de red no internas y 0.1s para direcciones de red internas |
| `-r`, `--retry` | reintentos, por defecto 0 veces |
