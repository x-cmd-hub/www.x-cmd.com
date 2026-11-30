---
url: /es/mod/docker/snapx.md
---
# x docker snapx

Entrar de forma interactiva en un contenedor especificado y ejecutar un comando.

## Ejemplos

Iniciar una shell interactiva en el contenedor llamado xal-jq.

```sh
x docker snapx --name xal-jq
```

## Uso

```sh
x docker snapx [OPTIONS] [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | El comando que se ejecutará dentro del contenedor (p. ej., sh, bash). |


## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--name`, `-n` |  | Especificar el nombre del contenedor al que entrar. |
| `--env`, `-e` |  | Establecer las variables de entorno que se pasan al contenedor, con el formato KEY=VALUE. |
| `--ws` |  | Especificar la ruta del espacio de trabajo que se montará en el contenedor desde el host. |
| `--user` |  | Establecer el usuario con el que se ejecutará el comando dentro del contenedor (p. ej., root, nobody). |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--pwd` | Establecer el directorio de trabajo dentro del contenedor. De forma predeterminada, se hereda la ruta actual. |
| `--root`, `-r` | Ejecutar el comando en el contenedor como root. Equivale a `--user root`. |
