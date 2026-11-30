---
url: /es/mod/tailer/unsub.md
---
# x tailer unsub

Dar de baja una cola de mensajes

## Ejemplos

Ejemplo: dar de baja mymq

```sh
x tailer unsub /tmp/subscriptions mymq
```

Ejemplo: dar de baja la suscripción única de mymq

```sh
x tailer unsub --once /tmp/subscriptions mymq
```

## Uso

```sh
x tailer unsub [FLAGS] <#1> <#2>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del directorio de suscripción |
| `#2` | Nombre del suscriptor |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--once` | Cancelar una suscripción única |
