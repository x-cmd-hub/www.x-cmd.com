---
url: /es/mod/install/--run.md
---
# x install --run

Ejecutar el comando de instalación para instalar el software (selección interactiva por defecto)

## Ejemplos

Seleccionar de forma interactiva y ejecutar un comando de instalación de Git

```sh
x install git
```

Instalar jq automáticamente con brew

```sh
x install --auto brew/jq
```

Seleccionar automáticamente el mejor método para instalar bun

```sh
x install --auto best/bun
```

## Uso

```sh
x install --run [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del software o formato con prefijo como brew/jq, sys/git, best/bun |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--auto` | Enrutar automáticamente según el prefijo (brew/*, apt/*, npm/*, sys/*, best/*, etc.) |
