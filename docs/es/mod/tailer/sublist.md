---
url: /es/mod/tailer/sublist.md
---
# x tailer sublist

Listar todos los suscriptores

## Ejemplos

Ejemplo: listar todos los suscriptores

```sh
x tailer sublist /tmp/subscriptions
```

Ejemplo: mostrar solo los suscriptores únicos

```sh
x tailer sublist --once /tmp/subscriptions
```

Ejemplo: mostrar solo los suscriptores permanentes

```sh
x tailer sublist --always /tmp/subscriptions
```

## Uso

```sh
x tailer sublist [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del directorio de suscripción |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--once` | Mostrar solo los suscriptores únicos |
| `--always` | Mostrar solo los suscriptores permanentes |
