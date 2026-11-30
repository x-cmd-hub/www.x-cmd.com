---
url: /es/mod/bfind.md
---
# x bfind

Búsqueda en anchura que comparte las reglas de poda con x find, resultados superficiales primero, ideal para exploración incremental


::: tip
Comparte el mismo modelo de poda de tres dimensiones que x find: (1) directorios ocultos, (2) ruido del proyecto, (3) directorios de plataforma de HOME. Consulta x find --help para más detalles.
:::

::: tip
La profundidad por defecto es 3. Usa --depth para ir más profundo. En proyectos de git, es preferible usar git ls-files y git grep.
:::


## Ejemplos

Búsqueda BFS en el directorio actual (3 capas por defecto)

```sh
x bfind .
```

Búsqueda de 5 capas

```sh
x bfind --depth 5 .
```

Mostrar todos los resultados

```sh
x bfind --all .
```

Excluir vendor y target, buscar archivos .go

```sh
x bfind --prune vendor:target -- . -name "*.go"
```

Búsqueda en HOME, desactivar la poda de HOME

```sh
x bfind --no-homeprune ~
```

Las tres dimensiones desactivadas, find sin procesar (modo BFS)

```sh
x bfind --unhide-all --reset-prune --no-homeprune -- .
```

Convertir la salida DFS de find al orden BFS

```sh
find . -name "*.go" | x bfind --dfs2bfs
```

Reordenar los resultados de x find por profundidad

```sh
x find . -type f | x bfind --dfs2bfs
```

Listar los archivos coincididos por grep, primero los superficiales

```sh
grep -rl "TODO" . | x bfind --dfs2bfs
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x bfind --dfs2bfs](/es/mod/bfind/--dfs2bfs.md) | Reordenar las rutas DFS de stdin al orden BFS |
