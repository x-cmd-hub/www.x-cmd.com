---
url: /pt-pt/mod/gh/repo-pr.md
---
# x gh repo pr

gestão de pull requests do repositório

## Exemplos

Listar os PR de &lt;owner/repo&gt; com estado aberto

```sh
x gh repo pr ls --repo <owner/repo>
```

Fundir por squash o PR &lt;pr_number&gt; em &lt;owner/repo&gt;

```sh
x gh repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gh repo pr ls](#x-gh-repo-pr-ls) | Listar pull requests |
| [x gh repo pr merge](#x-gh-repo-pr-merge) | Fundir pull request |
| [x gh repo pr create](#x-gh-repo-pr-create) | Criar pull request |
| [x gh repo pr edit](#x-gh-repo-pr-edit) | Editar pull request |
| [x gh repo pr info](#x-gh-repo-pr-info) | Mostrar informações do pull request |


### x gh repo pr ls

Listar pull requests


- **Exemplos**:

Listar os pull requests com estado aberto

```sh
x gh repo pr ls --repo <owner/repo>
```

- **Utilização**:

```sh
x gh repo pr ls
```

### x gh repo pr merge

Fundir pull request


- **Exemplos**:

Fundir por squash o PR &lt;pr_number&gt; em &lt;owner/repo&gt;

```sh
x gh repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Utilização**:

```sh
x gh repo pr merge <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


### x gh repo pr create

Criar pull request


- **Utilização**:

```sh
x gh repo pr create
```

### x gh repo pr edit

Editar pull request


- **Utilização**:

```sh
x gh repo pr edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


### x gh repo pr info

Mostrar informações do pull request


- **Utilização**:

```sh
x gh repo pr info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |
