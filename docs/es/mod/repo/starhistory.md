---
url: /es/mod/repo/starhistory.md
---
# x repo starhistory

Emite un TSV con el historial de estrellas (date	count) en TTY y lo añade a ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/star.tsv


::: tip
En repos propios: recorrido completo de stargazers, agrupado por fecha de starredAt, índice máximo por fecha: recupera todo el historial. En repos ajenos hay un repliegue automático: solo se registra el stargazer_count actual más la fecha de hoy; ejecuciones posteriores acumulan la serie temporal.
:::

::: tip
Archivo ausente = modo de reconstrucción; archivo presente = modo de adición (se obtiene el stargazer_count actual y se añade una fila para hoy). Varias adiciones en la misma fecha conservan el valor máximo.
:::


## Ejemplos

Primera ejecución: modo de reconstrucción, recorrido completo de stargazers, escribe todo el historial en TTY y en el archivo

```sh
x repo starhistory x-bash/repo
```

Ejecuciones posteriores: modo de adición, añade una fila con el stargazer_count de hoy

```sh
x repo starhistory x-bash/repo
```

Forzar la reconstrucción (sobrescribir el archivo existente)

```sh
x repo starhistory --rebuild x-bash/repo
```

## Uso

```sh
x repo starhistory [FLAGS] [SUB_COMMAND]
```

## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--rebuild` | Forzar un recorrido completo de stargazers y reconstruir el archivo (sobrescribiendo ~/.x-repo/.stat/&lt;owner&gt;/&lt;repo&gt;/star.tsv); sin la opción se añade al final |
| `-h` | Mostrar la ayuda de starhistory |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x repo starhistory id](#x-repo-starhistory-id) | Id del repositorio (p. ej. x-cmd/install); acepta owner/repo, gh/owner/repo, github.com/owner/repo; un @wtname final se elimina |


### x repo starhistory id

Id del repositorio (p. ej. x-cmd/install); acepta owner/repo, gh/owner/repo, github.com/owner/repo; un @wtname final se elimina


- **Uso**:

```sh
x repo starhistory id
```