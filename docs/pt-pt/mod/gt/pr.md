---
url: /pt-pt/mod/gt/pr.md
---
# x gt pr

Gestão de pull requests

## Exemplos

Lista os PRs abertos de &lt;owner/repo&gt;

```sh
x gt pr ls --repo <owner/repo>
```

Revisão aprovada, testes aprovados, fundir em squash o PR &lt;pr_number&gt; em &lt;owner/repo&gt;

```sh
x gt pr assign review --repo <owner/repo> <pr_number>
x gt pr tester test --repo <owner/repo> <pr_number>
x gt pr merge --repo <owner/repo> --merge_method squash <pr_number>

```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gt pr set](#x-gt-pr-set) | Configurar revisores e responsáveis de testes do repositório |
| [x gt pr ls](#x-gt-pr-ls) | Listar pull requests |
| [x gt pr create](#x-gt-pr-create) | Criar pull request |
| [x gt pr edit](#x-gt-pr-edit) | Editar pull request |
| [x gt pr info](#x-gt-pr-info) | Mostrar informações do pull request |
| [x gt pr log](#x-gt-pr-log) | Listar o registo do pull request |
| [x gt pr commit](#x-gt-pr-commit) | Listar as mensagens de commit do pull request |
| [x gt pr browse](#x-gt-pr-browse) | Abrir o pull request no navegador |
| [x gt pr merge](#x-gt-pr-merge) | Fundir o pull request |
| [x gt pr assign](#x-gt-pr-assign) | Gestão de revisores de pull requests do repositório |
| [x gt pr tester](#x-gt-pr-tester) | Gestão de responsáveis de testes de pull requests do repositório |


### x gt pr set

Configurar revisores e responsáveis de testes do repositório


- **Exemplos**:

Definir x-foo e x-bar como revisores e responsáveis de testes do repositório &lt;owner/repo&gt;

```sh
x gt repo pr set --repo <owner/repo> --assignees "x-foo,x-bar" --testers "x-foo,x-bar"
```

- **Utilização**:

```sh
x gt pr set [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--assignees` &lt;userlist(separator ,)&gt; | Lista de nomes de utilizador dos revisores |
| `--testers` &lt;userlist(separator ,)&gt; | Lista de nomes de utilizador dos responsáveis de testes |
| `--assignees_number` &lt;num&gt; | Número de revisores |
| `--testers_number` &lt;num&gt; | Número de responsáveis de testes |
| `--json`, `-j` | Saída de dados JSON em bruto |


### x gt pr ls

Listar pull requests


- **Utilização**:

```sh
x gt pr ls [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--state` &lt;open,merged,closed,all&gt; | Estado do PR |
| `--head` &lt;branch&gt; | Ramo de origem |
| `--base` &lt;branch&gt; | Ramo de destino |
| `--since` &lt;ISO 8601&gt; | Desde a data de atualização |
| `--sort` &lt;created,updated...&gt; | Método de ordenação |
| `--direction` &lt;desc,asc&gt; | Direção de ordenação |
| `--milestone_number` &lt;id&gt; | ID do marco |
| `--labels` &lt;labels(separator ,)&gt; | Filtrar por etiquetas |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Número de dados por página |
| `--json`, `-j` | Saída de dados JSON em bruto |
| `--csv` | Saída de dados CSV em bruto |
| `--yml` | Saída de dados YML em bruto |


### x gt pr create

Criar pull request


- **Utilização**:

```sh
x gt pr create [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--title` &lt;title&gt; | Título do pull request |
| `--head` &lt;branch&gt; | Ramo de origem |
| `--base` &lt;branch&gt; | Ramo de destino |
| `--body` &lt;content&gt; | Conteúdo do pull request |
| `--milestone_number` &lt;id&gt; | ID do marco |
| `--labels` &lt;labels(separator ,)&gt; | Etiquetas |
| `--issue` &lt;issue_id&gt; | ID da issue relacionada |
| `--assignees` &lt;userlist(separator ,)&gt; | Lista de nomes de utilizador dos revisores |
| `--testers` &lt;userlist(separator ,)&gt; | Lista de nomes de utilizador dos responsáveis de testes |
| `--assignees_number` &lt;num&gt; | Número de revisores |
| `--testers_number` &lt;num&gt; | Número de responsáveis de testes |
| `--close_related_issue` | Fechar a issue relacionada após a fusão |
| `--prune_source_branch` | Eliminar o ramo de origem após a fusão |
| `--draft` | Marcar o PR como rascunho |
| `--squash` | Fundir o PR em squash |
| `--json`, `-j` | Saída de dados JSON em bruto |


### x gt pr edit

Editar pull request


- **Utilização**:

```sh
x gt pr edit|ed [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--state` &lt;open,closed&gt; | Estado do pull request |
| `--title` &lt;title&gt; | Título do pull request |
| `--body` &lt;content&gt; | Conteúdo do pull request |
| `--milestone_number` &lt;id&gt; | ID do marco |
| `--labels` &lt;labels(separator ,)&gt; | Etiquetas |
| `--assignees_number` &lt;num&gt; | Número de revisores |
| `--testers_number` &lt;num&gt; | Número de responsáveis de testes |
| `--draft` | Marcar o PR como rascunho |
| `--squash` | Fundir o PR em squash |
| `--json`, `-j` | Saída de dados JSON em bruto |


### x gt pr info

Mostrar informações do pull request


- **Utilização**:

```sh
x gt pr info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |


### x gt pr log

Listar o registo do pull request


- **Utilização**:

```sh
x gt pr log <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |


### x gt pr commit

Listar as mensagens de commit do pull request


- **Utilização**:

```sh
x gt pr commit <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |


### x gt pr browse

Abrir o pull request no navegador


- **Utilização**:

```sh
x gt pr browse|b <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |


### x gt pr merge

Fundir o pull request


- **Utilização**:

```sh
x gt pr merge [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--merge_method` &lt;merge,squash,rebase&gt; | Método de merge |
| `--title` &lt;merge_title&gt; | Título da fusão |
| `--description` &lt;desc&gt; | Descrição da fusão |
| `--prune_source_branch` | Eliminar o ramo de origem |
| `--json`, `-j` | Saída de dados JSON em bruto |


### x gt pr assign

Gestão de revisores de pull requests do repositório


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x gt pr assign add](#x-gt-pr-assign-add) | Adicionar revisor |
| [x gt pr assign rm](#x-gt-pr-assign-rm) | Remover revisor |
| [x gt pr assign reset](#x-gt-pr-assign-reset) | Repor revisores |
| [x gt pr assign review](#x-gt-pr-assign-review) | Gerir a aprovação do revisor |


### x gt pr assign add

Adicionar revisor


- **Utilização**:

```sh
x gt pr assign add <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |


### x gt pr assign rm

Remover revisor


- **Utilização**:

```sh
x gt pr assign rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |


### x gt pr assign reset

Repor revisores


- **Utilização**:

```sh
x gt pr assign reset <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |


### x gt pr assign review

Gerir a aprovação do revisor


- **Utilização**:

```sh
x gt pr assign review <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |


### x gt pr tester

Gestão de responsáveis de testes de pull requests do repositório


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x gt pr tester add](#x-gt-pr-tester-add) | Adicionar responsável de testes |
| [x gt pr tester rm](#x-gt-pr-tester-rm) | Remover responsável de testes |
| [x gt pr tester reset](#x-gt-pr-tester-reset) | Repor responsáveis de testes |
| [x gt pr tester test](#x-gt-pr-tester-test) | Gerir a aprovação dos testes |


### x gt pr tester add

Adicionar responsável de testes


- **Utilização**:

```sh
x gt pr tester add <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |


### x gt pr tester rm

Remover responsável de testes


- **Utilização**:

```sh
x gt pr tester rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |


### x gt pr tester reset

Repor responsáveis de testes


- **Utilização**:

```sh
x gt pr tester reset <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |


### x gt pr tester test

Gerir a aprovação dos testes


- **Utilização**:

```sh
x gt pr tester test <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |
