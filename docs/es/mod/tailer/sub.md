---
url: /es/mod/tailer/sub.md
---
# x tailer sub

Suscribir una cola de mensajes

## Ejemplos

Ejemplo: suscribir la cola mymq

```sh
x tailer sub /tmp/subscriptions mymq /tmp/mq
```

Ejemplo: suscribir una sola vez la cola mymq

```sh
x tailer sub --once /tmp/subscriptions mymq /tmp/mq
```

## Uso

```sh
x tailer sub [FLAGS] <#1> <#2> <#3>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del directorio de suscripción |
| `#2` | Nombre del suscriptor |
| `#3` | Ruta de la carpeta de la cola de mensajes |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--once` | Suscripción única, cancelada automáticamente tras publicar |
