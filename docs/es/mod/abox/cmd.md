---
url: /es/mod/abox/cmd.md
---
# x abox cmd

Ejecutar un comando en el contenedor (no interactivo)


::: tip Ejecuta el comando en el contenedor especificado sin asignar TTY.
Si no se indica el comando, se usa bash de forma predeterminada.

Si no se especifica un nombre de contenedor, se usa el contenedor llamado "abox-0" de forma predeterminada.
:::


## Ejemplos

Ejecutar ls -la en el contenedor mybox

```sh
x abox cmd -n mybox ls -la
```

Ejecutar apt update como root en el contenedor predeterminado

```sh
x abox cmd -r apt update
```

## Uso

```sh
x abox cmd [OPTIONS] [FLAGS] <#1>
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
