---
url: /pt-pt/mod/fjo/issue.md
---
# x fjo issue

Gestão de issues do repositório

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x fjo issue ls](#x-fjo-issue-ls) | Listar as issues do repositório |
| [x fjo issue create](#x-fjo-issue-create) | Criar uma issue |
| [x fjo issue edit](#x-fjo-issue-edit) | Editar uma issue |
| [x fjo issue close](#x-fjo-issue-close) | Fechar uma issue |
| [x fjo issue reopen](#x-fjo-issue-reopen) | Reabrir uma issue |


### x fjo issue ls

Listar as issues do repositório


- **Exemplos**:

Ver as issues fechadas com o rótulo "bug" no repositório x-cmd/x-cmd

```sh
x fjo issue ls --labels bug --state closed -r x-cmd/x-cmd
```

- **Utilização**:

```sh
x fjo issue ls
```

### x fjo issue create

Criar uma issue


- **Exemplos**:

Criar uma issue no repositório ollama/ollama com o título "A new bug" e o conteúdo "it is a new bug"

```sh
x fjo issue create -r ollama/ollama --title "A new bug" --body "it is a new bug"
```

- **Utilização**:

```sh
x fjo issue create
```

### x fjo issue edit

Editar uma issue


- **Utilização**:

```sh
x fjo issue edit|ed [OPTIONS] [FLAGS] <#1>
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


### x fjo issue close

Fechar uma issue


- **Exemplos**:

Fechar a issue com o ID 20.

```sh
x fjo issue close -r x-cmd/x-cmd 20
```

- **Utilização**:

```sh
x fjo issue close <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | o número que identifica a issue |


### x fjo issue reopen

Reabrir uma issue


- **Exemplos**:

Reabrir a issue com o ID 20 no repositório x-cmd/x-cmd

```sh
x fjo issue reopen -r x-cmd/x-cmd 20
```

- **Utilização**:

```sh
x fjo issue reopen <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | o número que identifica a issue |
