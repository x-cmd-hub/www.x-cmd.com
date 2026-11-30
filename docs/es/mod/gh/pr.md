---
url: /es/mod/gh/pr.md
---
# x gh pr

gestión de pull requests del repositorio

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gh pr ls](#x-gh-pr-ls) | Listar pull requests |
| [x gh pr merge](#x-gh-pr-merge) | Fusionar el pull request |
| [x gh pr create](#x-gh-pr-create) | Crear un pull request |
| [x gh pr edit](#x-gh-pr-edit) | Editar el pull request |
| [x gh pr info](#x-gh-pr-info) | Mostrar información del pull request |


### x gh pr ls

Listar pull requests


- **Ejemplos**:

Listar los PR en estado abierto del repositorio ollama/ollama

```sh
x gh pr ls --repo ollama/ollama
```

Listar los PR en estado cerrado del repositorio ollama/ollama

```sh
x gh pr ls --state closed --repo ollama/ollama
```

- **Uso**:

```sh
x gh pr ls
```

### x gh pr merge

Fusionar el pull request


- **Ejemplos**:

Hacer squash merge del pull request con ID 1 del repositorio `x-cmd/x-cmd`

```sh
x gh pr merge --repo x-cmd/x-cmd --merge_method squash 1
```

- **Uso**:

```sh
x gh pr merge <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Número de PR |


### x gh pr create

Crear un pull request


- **Ejemplos**:

Crea un nuevo PR en el repositorio x-cmd-pkg/x-cmd-pkg con el título "fix bug", la descripción "fix a bug", desde la rama `my_branch` hacia `main`.

```sh
x gh pr create --repo x-cmd-pkg/x-cmd-pkg --title "fix bug" --base main --body "fix a bug"  --head my_branch
```

- **Uso**:

```sh
x gh pr create
```

### x gh pr edit

Editar el pull request


- **Ejemplos**:

Cambia el título del pull request número 1 a "fix bug"

```sh
x gh pr create --repo x-cmd-pkg/x-cmd-pkg --title "fix bug" 1
```

- **Uso**:

```sh
x gh pr edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Número de PR |


### x gh pr info

Mostrar información del pull request


- **Ejemplos**:

Consulta el pull request número 1 del repositorio ollama/ollama

```sh
x gh pr info --repo ollama/ollama 1
```

- **Uso**:

```sh
x gh pr info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Número de PR |
