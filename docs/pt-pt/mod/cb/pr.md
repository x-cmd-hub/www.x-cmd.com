---
url: /pt-pt/mod/cb/pr.md
---
# x cb pr

Gestão de pull requests do repositório

## Exemplos

Listar os pull requests com estado aberto

```sh
x cb repo pr ls --state open --repo <owner/repo>
```

Cria um pull request no repositório x-cmd/x-cmd com o título "The bug is fixed"

```sh
x cb repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x cb pr ls](#x-cb-pr-ls) | Listar pull requests |
| [x cb pr create](#x-cb-pr-create) | Criar um pull request |
| [x cb pr edit](#x-cb-pr-edit) | Editar um pull request |
| [x cb pr info](#x-cb-pr-info) | Mostrar informações do pull request |
| [x cb pr merge](#x-cb-pr-merge) | Fazer merge de um pull request |
| [x cb pr view](#x-cb-pr-view) | Abrir o pull request no navegador |


### x cb pr ls

Listar pull requests


- **Exemplos**:

Lista os pull requests com estado aberto

```sh
x cb repo pr ls --state open --repo <owner/repo>
```

- **Utilização**:

```sh
x cb pr ls [OPTIONS] [FLAGS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | Filtrar pull requests por estado |
| `--sort` &lt;way&gt; |  | Ordenar pull requests |
| `--labels` &lt;labels&gt; |  | rótulos da issue |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_proprietário&gt;/&lt;caminho_do_repositório&gt; |
| `--milestone` &lt;id&gt; | número de marco |
| `--page` &lt;num&gt; | página de destino |
| `--limit` &lt;num&gt; | número de dados por página |
| `--json`, `-j` | emitir dados JSON em bruto |
| `--csv` | emitir dados csv |
| `--yml` | emitir dados yml |


### x cb pr create

Criar um pull request


- **Exemplos**:

Cria um pull request no repositório x-cmd/x-cmd com o título "The bug is fixed"

```sh
x cb repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Utilização**:

```sh
x cb pr create [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_proprietário&gt;/&lt;caminho_do_repositório&gt; |
| `--title` &lt;title&gt; | título do pull request |
| `--head` &lt;branch&gt; | branch de origem |
| `--base` &lt;branch&gt; | branch de destino |
| `--body` &lt;content&gt; | conteúdo do pull request |
| `--due_date` &lt;timestamp&gt; | data de vencimento |
| `--assignee` &lt;assignee&gt; | Utilizador responsável por este pull request |
| `--assignees` &lt;array&gt; | Utilizador responsável por este pull request |
| `--milestone` &lt;id&gt; | número do marco |
| `--labels` &lt;labels&gt; | labels |
| `--json`, `-j` | apresentar os dados JSON em bruto |


### x cb pr edit

Editar um pull request


- **Utilização**:

```sh
x cb pr edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | estado do pull request |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_proprietário&gt;/&lt;caminho_do_repositório&gt; |
| `--title` &lt;title&gt; | Título do pull request |
| `--base` &lt;branch&gt; | branch de destino |
| `--body` &lt;content&gt; | conteúdo do pull request |
| `--due_date` &lt;timestamp&gt; | data de vencimento |
| `--unset_due_date` | remover a data de vencimento |
| `--assignee` &lt;assignee&gt; | utilizador responsável por este pull request |
| `--assignees` &lt;array&gt; | utilizador responsável por este pull request |
| `--milestone` &lt;id&gt; | número do marco |
| `--labels` &lt;labels&gt; | rótulos |
| `--allow_maintainer_edit` | permitir edição pelo mantenedor |
| `--json`, `-j` | apresenta os dados JSON em bruto |


### x cb pr info

Mostrar informações do pull request


- **Utilização**:

```sh
x cb pr info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


### x cb pr merge

Fazer merge de um pull request


- **Exemplos**:

Faz squash merge do PR &lt;pr_number&gt; em &lt;owner/repo&gt;

```sh
x cb repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Utilização**:

```sh
x cb pr merge [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--merge_method` &lt;merge_method&gt; |  | método de merge |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_proprietário&gt;/&lt;caminho_do_repositório&gt; |
| `--MergeCommitID` &lt;string&gt; | ID do commit de merge |
| `--MergeMessageField` &lt;string&gt; | campo da mensagem de merge |
| `--MergeTitleField` &lt;string&gt; | campo do título de merge |
| `--head_commit_id` &lt;string&gt; | ID do commit de cabeça |
| `--force_merge` | forçar o merge |
| `--delete_branch_after_merge` | eliminar o branch após o merge |
| `--merge_when_checks_succeed` | fazer merge quando as verificações tiverem sucesso |


### x cb pr view

Abrir o pull request no navegador


- **Utilização**:

```sh
x cb pr view <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |
