---
url: /es/mod/gh/repo-pr.md
---
# x gh repo pr

gestión de pull requests del repositorio

## Ejemplos

Listar los PR de &lt;owner/repo&gt; con estado abierto

```sh
x gh repo pr ls --repo <owner/repo>
```

Fusionar con squash la PR &lt;pr_number&gt; en &lt;owner/repo&gt;

```sh
x gh repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gh repo pr ls](#x-gh-repo-pr-ls) | Listar pull requests |
| [x gh repo pr merge](#x-gh-repo-pr-merge) | Fusionar pull request |
| [x gh repo pr create](#x-gh-repo-pr-create) | Crear pull request |
| [x gh repo pr edit](#x-gh-repo-pr-edit) | Editar pull request |
| [x gh repo pr info](#x-gh-repo-pr-info) | Mostrar información del pull request |


### x gh repo pr ls

Listar pull requests


- **Ejemplos**:

Listar los pull requests con estado abierto

```sh
x gh repo pr ls --repo <owner/repo>
```

- **Uso**:

```sh
x gh repo pr ls
```

### x gh repo pr merge

Fusionar pull request


- **Ejemplos**:

Fusionar con squash la PR &lt;pr_number&gt; en &lt;owner/repo&gt;

```sh
x gh repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Uso**:

```sh
x gh repo pr merge <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de PR |


### x gh repo pr create

Crear pull request


- **Uso**:

```sh
x gh repo pr create
```

### x gh repo pr edit

Editar pull request


- **Uso**:

```sh
x gh repo pr edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de PR |


### x gh repo pr info

Mostrar información del pull request


- **Uso**:

```sh
x gh repo pr info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | número de PR |
