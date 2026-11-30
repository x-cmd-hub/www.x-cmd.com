---
url: /es/mod/repo/init.md
---
# x repo init

Lleva un bare vacío de sin inicializar a inicializado: genera un README mínimo, hace commit, lo envía a main y luego adjunta el worktree predeterminado

## Uso

```sh
x repo init [FLAGS] [SUB_COMMAND]
```

## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-h` | Mostrar la ayuda de init |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x repo init id](#x-repo-init-id) | Id del repositorio (p. ej. x-bash/repo); clona primero el bare si no existe |


### x repo init id

Id del repositorio (p. ej. x-bash/repo); clona primero el bare si no existe


- **Uso**:

```sh
x repo init id
```