---
url: /es/mod/abox/rebuild.md
---
# x abox rebuild

Reconstruir la imagen de abox desde la base ubuntu omitiendo la caché


::: tip Instala curl, jq, sqlite3, git, openssh, tmux, doas y --xenv instala claude-code, codex, opencode.
--no-cache fuerza a reejecutar desde cero las capas de apt y las instalaciones de xenv.
:::


## Ejemplos

Forzar la reconstrucción de la imagen de abox

```sh
x abox rebuild
```

## Uso

```sh
x abox rebuild
```