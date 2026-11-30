---
url: /es/mod/git/clone.md
---
# x git clone

Clonación completa con todas las opciones, aplica gitconfig tras clonar


::: tip `clone` es el comando de clonación completo y admite todas las opciones de `git clone`.
Tras clonar entra automáticamente en el directorio y aplica `x git config apply`.

Admite varios atajos de URL:
- `:gh/user/repo` → git@github.com:user/repo
- `:gt/user/repo` → git@gitee.com:user/repo
- `:gl/user/repo` → git@gitlab.com:user/repo
- `repo` → se completa automáticamente con el propietario predeterminado
:::


## Uso

```sh
x git clone <#1> <#2>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta o URL del repositorio (admite atajos :gh/:gt/:gl) |
| `#2` | directorio |
