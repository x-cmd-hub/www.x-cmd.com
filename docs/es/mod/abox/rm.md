---
url: /es/mod/abox/rm.md
---
# x abox rm

Eliminar el contenedor abox especificado


::: tip Elimina el contenedor a la fuerza aunque esté en ejecución.
Si no se especifica un nombre de contenedor, se elimina por defecto el contenedor llamado "abox-0".
:::


## Ejemplos

Eliminar el contenedor predeterminado abox-0

```sh
x abox rm
```

Eliminar el contenedor llamado mybox

```sh
x abox rm mybox
```

## Uso

```sh
x abox rm [OPTIONS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del contenedor |


## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `-n`, `--name` |  | Nombre del contenedor |
