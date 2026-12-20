---
url: /es/mod/repo/rm.md
---
# x repo rm

Elimina un repositorio: quita todos los worktrees con git worktree remove y luego el bare (peligroso: el bare guarda la única copia de los commits)

## Uso

```sh
x repo rm [FLAGS] [SUB_COMMAND]
```

## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-h` | Mostrar la ayuda de rm |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x repo rm id](#x-repo-rm-id) | Id del repositorio (p. ej. x-bash/repo) |


### x repo rm id

Id del repositorio (p. ej. x-bash/repo)


- **Uso**:

```sh
x repo rm id
```