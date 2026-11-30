---
url: /es/mod/git/ci.md
---
# x git ci

registrar los cambios en el repositorio con un mensaje de commit generado por IA opcional


::: tip Sin `-m`, se llama automáticamente a la IA para generar un mensaje conforme
a Conventional Commits basándose en `git diff`.

Con `-m`, se usa el mensaje indicado. Los demás argumentos se pasan a `git commit` nativo.
:::


## Ejemplos

Ejemplo: generar el mensaje de commit con IA (a partir de git diff)

```sh
x git ci
```

Ejemplo: confirmar con el mensaje indicado

```sh
x git ci -m 'feat: add user login'
```

Ejemplo: combinar -m con --author

```sh
x git ci -m 'fix: typo' --author='name@email.com'
```

## Uso

```sh
x git ci|commit <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | extiende las opciones de `git commit` (--amend, --author, -S, etc.) |
