---
url: /es/mod/fsiter/--dfs.md
---
# x fsiter --dfs

Recorrido en profundidad del árbol de directorios

## Uso

```sh
x fsiter --dfs <#1> <#2> <#3> <#4>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del directorio inicial |
| `#2` | Profundidad inicial (0 por defecto, nivel actual) |
| `#3` | Profundidad máxima desde la inicial (0 por defecto = solo hijos directos) |
| `#4` | Comando de devolución de llamada que se ejecuta para cada elemento |
