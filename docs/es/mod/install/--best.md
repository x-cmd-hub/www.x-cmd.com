---
url: /es/mod/install/--best.md
---
# x install --best

Seleccionar automáticamente el mejor método de instalación según la prioridad

## Ejemplos

Seleccionar automáticamente el mejor método para instalar bun

```sh
x install --best bun
```

Imprimir el mejor comando de instalación de bun sin ejecutarlo

```sh
x install --best --printcmd bun
```

Instalar bun dando prioridad a brew y recurriendo a xpkg

```sh
x install --best --priority brew,xpkg bun
```

Instalación por lotes usando el mejor método

```sh
x install --best bun vim
```

## Uso

```sh
x install --best [OPTIONS] [FLAGS] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del software que se va a instalar |


## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `-p`, `--priority` |  | Lista de prioridad de herramientas separada por comas (p. ej. brew,apt,uv) |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--printcmd`, `--dry-run` | Imprimir el mejor comando de instalación sin ejecutarlo |
