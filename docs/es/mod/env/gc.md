---
url: /es/mod/env/gc.md
---
# x env gc

Desinstala el paquete especificado (si existe) sin afectar a los paquetes activos ni a las dependencias, y luego elimina los paquetes huérfanos para liberar espacio en disco.

## Ejemplos

Selección interactiva del paquete pkg especificado para la recolección de basura

```sh
x env gc
```

Eliminar yq, jq y borrar otros paquetes reciclables. q

```sh
x env gc yq jq
```

## Uso

```sh
x env gc|cleanup [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre del paquete |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--force` | Forzar la ejecución del mecanismo de reciclaje |
