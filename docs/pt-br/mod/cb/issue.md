---
url: /pt-br/mod/cb/issue.md
---
# x cb issue

Gerenciamento de issues do repositório

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x cb issue ls](#x-cb-issue-ls) | Listar issues do repositório |
| [x cb issue create](#x-cb-issue-create) | Criar issue |
| [x cb issue edit](#x-cb-issue-edit) | Editar issue |
| [x cb issue close](#x-cb-issue-close) | Fechar issue |
| [x cb issue reopen](#x-cb-issue-reopen) | Reabrir issue |


### x cb issue ls

Listar issues do repositório


- **Exemplo**:

Exibir issues fechadas com o rótulo "bug" no repositório x-cmd/x-cmd

```sh
x cb issue ls --labels bug --state closed -r x-cmd/x-cmd
```

- **Uso**:

```sh
x cb issue ls
```

### x cb issue create

Criar issue


- **Exemplo**:

Criar uma issue no repositório ollama/ollama com o título "A new bug" e o conteúdo "it is a new bug"

```sh
x cb issue create -r ollama/ollama --title "A new bug" --body "it is a new bug"
```

- **Uso**:

```sh
x cb issue create
```

### x cb issue edit

Editar issue


- **Uso**:

```sh
x cb issue edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O número que identifica a issue |


- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | estado da issue |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_proprietário&gt;/&lt;caminho_do_repositório&gt; |
| `--title` &lt;string&gt; | título da issue |
| `--ref` &lt;base&gt; | nome da branch base ou .sha=&lt;ref_SHA&gt; |
| `--body` &lt;string&gt; | O conteúdo da issue |
| `--assignees` &lt;Array&gt; | Usuário responsável por este pull request |
| `--milestone` &lt;id&gt; | número do marco |
| `--due_date` &lt;timestamp&gt; | data de vencimento |
| `--unset_due_date` | remover a data de vencimento |
| `--json`, `-j` | exibe dados JSON brutos |


### x cb issue close

Fechar issue


- **Exemplo**:

Fechar a issue com ID 20.

```sh
x cb issue close -r x-cmd/x-cmd 20
```

- **Uso**:

```sh
x cb issue close <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | o número que identifica a issue |


### x cb issue reopen

Reabrir issue


- **Exemplo**:

Reabrir a issue com ID 20 no repositório x-cmd/x-cmd

```sh
x cb issue reopen -r x-cmd/x-cmd 20
```

- **Uso**:

```sh
x cb issue reopen <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | o número que identifica a issue |
