---
url: /pt-pt/mod/cb/issue.md
---
# x cb issue

Gestão de issues do repositório

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x cb issue ls](#x-cb-issue-ls) | Listar issues do repositório |
| [x cb issue create](#x-cb-issue-create) | Criar issue |
| [x cb issue edit](#x-cb-issue-edit) | Editar issue |
| [x cb issue close](#x-cb-issue-close) | Fechar issue |
| [x cb issue reopen](#x-cb-issue-reopen) | Reabrir issue |


### x cb issue ls

Listar issues do repositório


- **Exemplos**:

Mostrar issues fechadas com a etiqueta "bug" no repositório x-cmd/x-cmd

```sh
x cb issue ls --labels bug --state closed -r x-cmd/x-cmd
```

- **Utilização**:

```sh
x cb issue ls
```

### x cb issue create

Criar issue


- **Exemplos**:

Criar uma issue no repositório ollama/ollama com o título "A new bug" e o conteúdo "it is a new bug"

```sh
x cb issue create -r ollama/ollama --title "A new bug" --body "it is a new bug"
```

- **Utilização**:

```sh
x cb issue create
```

### x cb issue edit

Editar issue


- **Utilização**:

```sh
x cb issue edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O número que identifica a issue |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | estado da issue |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_proprietário&gt;/&lt;caminho_do_repositório&gt; |
| `--title` &lt;string&gt; | título da issue |
| `--ref` &lt;base&gt; | nome da branch base ou .sha=&lt;ref_SHA&gt; |
| `--body` &lt;string&gt; | O conteúdo da issue |
| `--assignees` &lt;Array&gt; | Utilizador responsável por este pull request |
| `--milestone` &lt;id&gt; | número do marco |
| `--due_date` &lt;timestamp&gt; | data de vencimento |
| `--unset_due_date` | remover a data de vencimento |
| `--json`, `-j` | apresenta dados JSON em bruto |


### x cb issue close

Fechar issue


- **Exemplos**:

Fechar a issue com ID 20.

```sh
x cb issue close -r x-cmd/x-cmd 20
```

- **Utilização**:

```sh
x cb issue close <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | o número que identifica a issue |


### x cb issue reopen

Reabrir issue


- **Exemplos**:

Reabrir a issue com ID 20 no repositório x-cmd/x-cmd

```sh
x cb issue reopen -r x-cmd/x-cmd 20
```

- **Utilização**:

```sh
x cb issue reopen <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | o número que identifica a issue |
