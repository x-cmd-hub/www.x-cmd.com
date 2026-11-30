---
url: /es/mod/abox/cmdi.md
---
# x abox cmdi

Ejecutar un comando en el contenedor (interactivo)


::: tip Ejecuta el comando en el contenedor especificado de forma interactiva con TTY asignado.
Si no se indica el comando, se usa bash de forma predeterminada.

Si no se especifica un nombre de contenedor, se usa el contenedor llamado "abox-0" de forma predeterminada.
:::


## Ejemplos

Iniciar bash interactivo en el contenedor mybox

```sh
x abox cmdi -n mybox bash
```

Iniciar bash interactivo como root en el contenedor predeterminado

```sh
x abox cmdi -r bash
```

## Uso

```sh
x abox cmdi [OPTIONS] [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Comando que se ejecutará |


## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `-n`, `--name` |  | Nombre del contenedor |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-r`, `--root` | Ejecutar el comando como usuario root |
