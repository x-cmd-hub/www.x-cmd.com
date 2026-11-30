---
url: /es/mod/shodan/internetdb.md
---
# x shodan internetdb

Consultar información de una dirección IP en la base de datos de red de Shodan

## Ejemplos

Obtener información sobre la IP pública del host actual

```sh
x shodan idb
```

Obtener información sobre 8.8.8.8

```sh
x shodan idb 8.8.8.8
```

## Uso

```sh
x shodan internetdb|idb <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Proporciona una IP. Si no se proporciona ninguna IP, el programa usará automáticamente `x shodan ip` para obtener la IP externa del host actual y realizar la consulta. |
