---
url: /es/mod/cht.md
---
# x cht

El contenido procede de cheat.sh. Comparado con el documento de ayuda, este módulo ofrece ejemplos de uso completos y concisos, fáciles de localizar, similares a «chuletas».

## Ejemplos

Ejemplo: obtener la chuleta del comando ls

```sh
x cht ls
```

Ejemplo: obtener la chuleta del lenguaje Python

```sh
x cht python
```

Ejemplo: obtener ejemplos relacionados con hello en Python

```sh
x cht python/hello
```

Ejemplo: buscar chuletas que contengan 'python'

```sh
x cht -s python
```

Ejemplo: buscar 'python' recursivamente en todas las chuletas

```sh
x cht -s -r python
```

Ejemplo: buscar 'PYTHON' sin distinguir mayúsculas

```sh
x cht -s -i PYTHON
```

Ejemplo: buscar usando '.py' como límite de palabra

```sh
x cht -s -b .py
```

Ejemplo: obtener una chuleta de Python para principiantes

```sh
x cht --learn python
```

Ejemplo: obtener una colección de trucos de una línea de Python

```sh
x cht 1line python
```

Ejemplo: obtener una colección de ejemplos curiosos de Python

```sh
x cht weirdness python
```

Ejemplo: listar todas las chuletas disponibles

```sh
x cht -l
```

Ejemplo: mostrar la introducción y la guía de uso de cheat.sh

```sh
x cht -i
```

## Uso

```sh
x cht [OPTIONS] [FLAGS] [SUB_COMMAND] <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del comando, lenguaje de programación y chuletas (como python/hello) |


## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--1line`, `:1line`, `1line` |  | Una colección de código de una sola línea para lenguajes de programación |
| `--weirdness` |  | Una colección de ejemplos curiosos en lenguajes de programación |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-h`, `--help` | Mostrar la ayuda sobre el uso del módulo cht |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x cht :intro](/es/mod/cht/:intro.md) | introducción a cheat.sh, que cubre las preguntas de uso más importantes |
| [x cht :list](/es/mod/cht/:list.md) | listar todas las chuletas |
| [x cht --search](/es/mod/cht/--search.md) | Buscar una palabra clave |
| [x cht :learn](/es/mod/cht/:learn.md) | muestra una chuleta de lenguaje «learn-x-in-minutes» perfecta para empezar con el lenguaje |
| [x cht :h](/es/mod/cht/:h.md) | Obtener el manual de usuario de cheat.sh |
