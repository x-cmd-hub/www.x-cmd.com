---
url: /es/mod/gh/issue.md
---
# x gh issue

gestión de issues del repositorio

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gh issue ls](#x-gh-issue-ls) | Listar issues del repositorio |
| [x gh issue close](#x-gh-issue-close) | Cerrar issue |
| [x gh issue create](#x-gh-issue-create) | Crear issue |
| [x gh issue edit](#x-gh-issue-edit) | Editar issue |
| [x gh issue reopen](#x-gh-issue-reopen) | Reabrir issue |


### x gh issue ls

Listar issues del repositorio


- **Ejemplos**:

Ver issues cerrados con la etiqueta "bug" en el repositorio x-cmd/x-cmd

```sh
x gh issue ls --labels bug --state closed  -r x-cmd/x-cmd
```

- **Uso**:

```sh
x gh issue ls
```

### x gh issue close

Cerrar issue


- **Ejemplos**:

Cerrar el issue con ID 20.

```sh
x gh issue reopen -r x-cmd/x-cmd 20
```

- **Uso**:

```sh
x gh issue close <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El número que identifica el issue |


### x gh issue create

Crear issue


- **Ejemplos**:

Creó un issue en el repositorio x-cmd/x-cmd con el título "A new bug", el contenido "it is a new bug" y la etiqueta "bug"

```sh
x gh issue create -r ollama/ollama --title "A new bug" --body "it is a new bug" --labels bug
```

- **Uso**:

```sh
x gh issue create
```

### x gh issue edit

Editar issue


- **Uso**:

```sh
x gh issue edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El número que identifica el issue |


### x gh issue reopen

Reabrir issue


- **Ejemplos**:

Reabrir el issue con ID 20 en el repositorio x-cmd/x-cmd

```sh
x gh issue reopen -r x-cmd/x-cmd 20
```

- **Uso**:

```sh
x gh issue reopen <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El número que identifica el issue |
