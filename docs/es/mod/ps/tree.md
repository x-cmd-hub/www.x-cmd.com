---
url: /es/mod/ps/tree.md
---
# x ps tree

Mostrar el árbol de procesos mediante recorrido BFS.

Admite varios formatos de salida y puede detectarse automáticamente según stdout.

## Ejemplos

Ejemplo: Mostrar el árbol de procesos del PID 1 (salida TSV por defecto)

```sh
x ps tree 1
```

Ejemplo: Salida en formato CSV

```sh
x ps tree 1 --csv
```

Ejemplo: Salida solo de los PID de los procesos hijos

```sh
x ps tree 1 --pidlist
```

Ejemplo: Salida invertida (de la hoja a la raíz)

```sh
x ps tree 1 --reverse
```

Ejemplo: Ver con una interfaz de usuario interactiva

```sh
x ps tree 1 --app
```

## Uso

```sh
x ps tree <#1>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | PID raíz para el recorrido del árbol (predeterminado: 1) |
