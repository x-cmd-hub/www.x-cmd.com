---
url: /pt-br/mod/gh/repo-pr.md
---
# x gh repo pr

gestão de pull requests do repositório

## Exemplo

Listar os PR de &lt;owner/repo&gt; com estado aberto

```sh
x gh repo pr ls --repo <owner/repo>
```

Fundir por squash o PR &lt;pr_number&gt; em &lt;owner/repo&gt;

```sh
x gh repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gh repo pr ls](#x-gh-repo-pr-ls) | Listar pull requests |
| [x gh repo pr merge](#x-gh-repo-pr-merge) | Fundir pull request |
| [x gh repo pr create](#x-gh-repo-pr-create) | Criar pull request |
| [x gh repo pr edit](#x-gh-repo-pr-edit) | Editar pull request |
| [x gh repo pr info](#x-gh-repo-pr-info) | Mostrar informações do pull request |


### x gh repo pr ls

Listar pull requests


- **Exemplo**:

Listar os pull requests com estado aberto

```sh
x gh repo pr ls --repo <owner/repo>
```

- **Uso**:

```sh
x gh repo pr ls
```

### x gh repo pr merge

Fundir pull request


- **Exemplo**:

Fundir por squash o PR &lt;pr_number&gt; em &lt;owner/repo&gt;

```sh
x gh repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Uso**:

```sh
x gh repo pr merge <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


### x gh repo pr create

Criar pull request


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

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


### x gh repo pr info

Mostrar informações do pull request


- **Uso**:

```sh
x gh repo pr info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |
