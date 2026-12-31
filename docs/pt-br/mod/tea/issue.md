---
url: /pt-br/mod/tea/issue.md
---
# x tea issue

gerenciamento de issues do repositório

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x tea issue ls](#x-tea-issue-ls) | Listar issues do repositório |
| [x tea issue create](#x-tea-issue-create) | Criar issue |
| [x tea issue edit](#x-tea-issue-edit) | Editar issue |
| [x tea issue close](#x-tea-issue-close) | Fechar issue |
| [x tea issue reopen](#x-tea-issue-reopen) | Reabrir issue |


### x tea issue ls

Listar issues do repositório


- **Exemplo**:

Ver issues fechados com o rótulo "bug" no repositório x-cmd/x-cmd

```sh
x tea issue ls --labels bug --state closed -r x-cmd/x-cmd
```

- **Uso**:

```sh
x tea issue ls
```

### x tea issue create

Criar issue


- **Exemplo**:

Criar uma issue no repositório ollama/ollama com o título "A new bug" e o conteúdo "it is a new bug"

```sh
x tea issue create -r ollama/ollama --title "A new bug" --body "it is a new bug"
```

- **Uso**:

```sh
x tea issue create
```

### x tea issue edit

Editar issue


- **Uso**:

```sh
x tea issue edit|ed [OPTIONS] [FLAGS] <#1>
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


### x tea issue close

Fechar issue


- **Exemplo**:

Fechar a issue com o ID 20.

```sh
x tea issue close -r x-cmd/x-cmd 20
```

- **Uso**:

```sh
x tea issue close <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | o número que identifica a issue |


### x tea issue reopen

Reabrir issue


- **Exemplo**:

Reabrir a issue com o ID 20 no repositório x-cmd/x-cmd

```sh
x tea issue reopen -r x-cmd/x-cmd 20
```

- **Uso**:

```sh
x tea issue reopen <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | o número que identifica a issue |
