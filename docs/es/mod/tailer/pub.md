---
url: /es/mod/tailer/pub.md
---
# x tailer pub

Publicar un mensaje a todos los suscriptores

## Ejemplos

Ejemplo: publicar un mensaje a todos los suscriptores

```sh
x tailer pub /tmp/subscriptions "hello world"
```

Ejemplo: publicar solo a los suscriptores únicos

```sh
x tailer pub --once /tmp/subscriptions "hello world"
```

## Uso

```sh
x tailer pub [FLAGS] <#1> <#2>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del directorio de suscripción |
| `#2` | Mensaje para publicar (no debe contener saltos de línea) |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--once` | Publicar solo a los suscriptores únicos |
