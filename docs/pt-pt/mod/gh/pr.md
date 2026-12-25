---
url: /pt-pt/mod/gh/pr.md
---
# x gh pr

gestão de pull requests do repositório

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gh pr ls](#x-gh-pr-ls) | Listar pull requests |
| [x gh pr merge](#x-gh-pr-merge) | Fazer o merge do pull request |
| [x gh pr create](#x-gh-pr-create) | Criar pull request |
| [x gh pr edit](#x-gh-pr-edit) | Editar pull request |
| [x gh pr info](#x-gh-pr-info) | Mostrar informações do pull request |


### x gh pr ls

Listar pull requests


- **Exemplos**:

Listar PRs abertos do repositório ollama/ollama

```sh
x gh pr ls --repo ollama/ollama
```

Listar PRs fechados do repositório ollama/ollama

```sh
x gh pr ls --state closed --repo ollama/ollama
```

- **Utilização**:

```sh
x gh pr ls
```

### x gh pr merge

Fazer o merge do pull request


- **Exemplos**:

Fazer squash merge do pull request com ID 1 do repositório `x-cmd/x-cmd`

```sh
x gh pr merge --repo x-cmd/x-cmd --merge_method squash 1
```

- **Utilização**:

```sh
x gh pr merge <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |


### x gh pr create

Criar pull request


- **Exemplos**:

Cria um novo PR no repositório x-cmd-pkg/x-cmd-pkg com o título "fix bug", a descrição "fix a bug", a partir do branch `my_branch` para `main`.

```sh
x gh pr create --repo x-cmd-pkg/x-cmd-pkg --title "fix bug" --base main --body "fix a bug"  --head my_branch
```

- **Utilização**:

```sh
x gh pr create
```

### x gh pr edit

Editar pull request


- **Exemplos**:

Altera o título do pull request número 1 para "fix bug"

```sh
x gh pr create --repo x-cmd-pkg/x-cmd-pkg --title "fix bug" 1
```

- **Utilização**:

```sh
x gh pr edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |


### x gh pr info

Mostrar informações do pull request


- **Exemplos**:

Consulta o pull request número 1 do repositório ollama/ollama

```sh
x gh pr info --repo ollama/ollama 1
```

- **Utilização**:

```sh
x gh pr info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |
