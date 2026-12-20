---
url: /es/mod/repo/init.md
---
# x repo init

Lleva un bare de sin inicializar a inicializado: crea el bare si falta (clona el remoto si está disponible, si no crea uno local), genera un README mínimo, hace commit, lo envía a main y luego adjunta el worktree predeterminado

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
| [x repo init id](#x-repo-init-id) | Id del repositorio (p. ej. x-bash/repo); el bare se crea bajo demanda si falta |


### x repo init id

Id del repositorio (p. ej. x-bash/repo); el bare se crea bajo demanda si falta


- **Uso**:

```sh
x repo init id
```