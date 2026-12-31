---
url: /pt-br/mod/fjo/pr.md
---
# x fjo pr

Gerenciamento de pull requests do repositório

## Exemplo

Listar pull requests com estado aberto

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

Cria um pull request no repositório x-cmd/x-cmd com o título "The bug is fixed"

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x fjo pr ls](#x-fjo-pr-ls) | Listar pull requests |
| [x fjo pr create](#x-fjo-pr-create) | Criar pull request |
| [x fjo pr edit](#x-fjo-pr-edit) | Editar pull request |
| [x fjo pr info](#x-fjo-pr-info) | Mostrar informações do pull request |
| [x fjo pr merge](#x-fjo-pr-merge) | Mesclar pull request |
| [x fjo pr view](#x-fjo-pr-view) | Usar o navegador para abrir o pull request |


### x fjo pr ls

Listar pull requests


- **Exemplo**:

Listar pull requests com estado aberto

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

- **Uso**:

```sh
x fjo pr ls [OPTIONS] [FLAGS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | Filtrar pull requests por estado |
| `--sort` &lt;way&gt; |  | Ordenar pull requests |
| `--labels` &lt;labels&gt; |  | rótulos da issue |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_proprietário&gt;/&lt;caminho_do_repositório&gt; |
| `--milestone` &lt;id&gt; | número de marco |
| `--page` &lt;num&gt; | página de destino |
| `--limit` &lt;num&gt; | número de dados por página |
| `--json`, `-j` | emitir dados JSON brutos |
| `--csv` | emitir dados csv |
| `--yml` | emitir dados yml |


### x fjo pr create

Criar pull request


- **Exemplo**:

Criou um pull request no repositório x-cmd/x-cmd com o título "The bug is fixed"

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Uso**:

```sh
x fjo pr create [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_proprietário&gt;/&lt;caminho_do_repositório&gt; |
| `--title` &lt;title&gt; | título do pull request |
| `--head` &lt;branch&gt; | branch de origem |
| `--base` &lt;branch&gt; | branch de destino |
| `--body` &lt;content&gt; | conteúdo do pull request |
| `--due_date` &lt;timestamp&gt; | data de vencimento |
| `--assignee` &lt;assignee&gt; | Usuário responsável por este pull request |
| `--assignees` &lt;array&gt; | Usuário responsável por este pull request |
| `--milestone` &lt;id&gt; | número do marco |
| `--labels` &lt;labels&gt; | labels |
| `--json`, `-j` | exibir os dados JSON brutos |


### x fjo pr edit

Editar pull request


- **Uso**:

```sh
x fjo pr edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--state` &lt;state&gt; |  | estado do pull request |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_proprietário&gt;/&lt;caminho_do_repositório&gt; |
| `--title` &lt;title&gt; | Título do pull request |
| `--base` &lt;branch&gt; | branch de destino |
| `--body` &lt;content&gt; | conteúdo do pull request |
| `--due_date` &lt;timestamp&gt; | data de vencimento |
| `--unset_due_date` | remover a data de vencimento |
| `--assignee` &lt;assignee&gt; | usuário responsável por este pull request |
| `--assignees` &lt;array&gt; | usuário responsável por este pull request |
| `--milestone` &lt;id&gt; | número do marco |
| `--labels` &lt;labels&gt; | rótulos |
| `--allow_maintainer_edit` | permitir edição pelo mantenedor |
| `--json`, `-j` | exibe os dados JSON brutos |


### x fjo pr info

Mostrar informações do pull request


- **Uso**:

```sh
x fjo pr info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


### x fjo pr merge

Mesclar pull request


- **Exemplo**:

Fazer squash merge do pull request &lt;pr_number&gt; em &lt;owner/repo&gt;

```sh
x fjo repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Uso**:

```sh
x fjo pr merge [OPTIONS] [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--merge_method` &lt;merge_method&gt; |  | método de merge |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_proprietário&gt;/&lt;caminho_do_repositório&gt; |
| `--MergeCommitID` &lt;string&gt; | ID do commit de merge |
| `--MergeMessageField` &lt;string&gt; | campo da mensagem de merge |
| `--MergeTitleField` &lt;string&gt; | campo do título de merge |
| `--head_commit_id` &lt;string&gt; | ID do commit de cabeça |
| `--force_merge` | forçar o merge |
| `--delete_branch_after_merge` | excluir o branch após o merge |
| `--merge_when_checks_succeed` | fazer merge quando as verificações tiverem sucesso |


### x fjo pr view

Usar o navegador para abrir o pull request


- **Uso**:

```sh
x fjo pr view <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |
