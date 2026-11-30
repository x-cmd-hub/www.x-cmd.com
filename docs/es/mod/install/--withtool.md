---
url: /es/mod/install/--withtool.md
---
# x install --withtool

Instalar con un gestor de paquetes específico


::: tip De forma predeterminada, se consultan los métodos de instalación registrados. Usa --direct para omitirlos y llamar directamente al gestor de paquetes:
x install --withtool brew bun — consultar el método registrado de brew para bun

x install --withtool brew --direct bun — instalar bun directamente con brew
:::


## Ejemplos

Instalar vim y bun con brew

```sh
x install --withtool brew vim bun
```

Imprimir los comandos de instalación de vim y bun con brew sin ejecutarlos

```sh
x install --withtool brew --printcmd vim bun
```

Instalar bun directamente con brew (omitir los métodos registrados)

```sh
x install --withtool brew --direct bun
```

## Uso

```sh
x install --withtool [FLAGS] <#1> <#2>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del gestor de paquetes (brew, apt, npm, pip, go, cargo, pixi, pkgx, etc.) |
| `#2` | Nombre del software que se va a instalar |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--direct` | Omitir los métodos registrados y usar directamente el gestor de paquetes para instalar |
| `--printcmd` | Imprimir el comando de instalación de la herramienta indicada sin ejecutarlo |
