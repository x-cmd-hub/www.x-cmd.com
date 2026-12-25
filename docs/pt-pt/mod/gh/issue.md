---
url: /pt-pt/mod/gh/issue.md
---
# x gh issue

gestão de issues do repositório

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gh issue ls](#x-gh-issue-ls) | Listar issues do repositório |
| [x gh issue close](#x-gh-issue-close) | Fechar issue |
| [x gh issue create](#x-gh-issue-create) | Criar issue |
| [x gh issue edit](#x-gh-issue-edit) | Editar issue |
| [x gh issue reopen](#x-gh-issue-reopen) | Reabrir issue |


### x gh issue ls

Listar issues do repositório


- **Exemplos**:

Ver issues fechadas com o rótulo "bug" no repositório x-cmd/x-cmd

```sh
x gh issue ls --labels bug --state closed  -r x-cmd/x-cmd
```

- **Utilização**:

```sh
x gh issue ls
```

### x gh issue close

Fechar issue


- **Exemplos**:

Fechar a issue com ID 20.

```sh
x gh issue reopen -r x-cmd/x-cmd 20
```

- **Utilização**:

```sh
x gh issue close <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O número que identifica a issue |


### x gh issue create

Criar issue


- **Exemplos**:

Criou uma issue no repositório x-cmd/x-cmd com o título "A new bug", o conteúdo "it is a new bug" e o rótulo "bug"

```sh
x gh issue create -r ollama/ollama --title "A new bug" --body "it is a new bug" --labels bug
```

- **Utilização**:

```sh
x gh issue create
```

### x gh issue edit

Editar issue


- **Utilização**:

```sh
x gh issue edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O número que identifica a issue |


### x gh issue reopen

Reabrir issue


- **Exemplos**:

Reabrir a issue com ID 20 no repositório x-cmd/x-cmd

```sh
x gh issue reopen -r x-cmd/x-cmd 20
```

- **Utilização**:

```sh
x gh issue reopen <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O número que identifica a issue |
