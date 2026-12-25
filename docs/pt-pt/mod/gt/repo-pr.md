---
url: /pt-pt/mod/gt/repo-pr.md
---
# x gt repo pr

gestão de pull requests do repositório

## Exemplos

Listar os PR em estado aberto de &lt;owner/repo&gt;

```sh
x gt repo pr ls --repo <owner/repo>
```

Passar na revisão, passar nos testes, fundir em squash o PR &lt;pr_number&gt; em &lt;owner/repo&gt;

```sh
x gt repo pr assign review --repo <owner/repo> <pr_number>
x gt repo pr tester test --repo <owner/repo> <pr_number>
x gt repo pr merge --repo <owner/repo> --merge_method squash <pr_number>

```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gt repo pr set](#x-gt-repo-pr-set) | Configurar revisores e responsáveis de testes do repositório |
| [x gt repo pr ls](#x-gt-repo-pr-ls) | Listar pull requests |
| [x gt repo pr create](#x-gt-repo-pr-create) | Criar pull request |
| [x gt repo pr edit](#x-gt-repo-pr-edit) | Editar pull request |
| [x gt repo pr info](#x-gt-repo-pr-info) | Mostrar informação do pull request |
| [x gt repo pr log](#x-gt-repo-pr-log) | Listar o registo do pull request |
| [x gt repo pr commit](#x-gt-repo-pr-commit) | Listar as mensagens de commit do pull request |
| [x gt repo pr web](#x-gt-repo-pr-web) | Abrir o pull request no navegador |
| [x gt repo pr merge](#x-gt-repo-pr-merge) | Fundir pull request |
| [x gt repo pr assign](#x-gt-repo-pr-assign) | gestão de revisores de pull requests do repositório |
| [x gt repo pr tester](#x-gt-repo-pr-tester) | gestão de testadores de pull requests do repositório |


### x gt repo pr set

Configurar revisores e responsáveis de testes do repositório


- **Exemplos**:

Definir x-foo e x-bar como revisores e responsáveis de testes do repositório &lt;owner/repo&gt;

```sh
x gt repo pr set --repo <owner/repo> --assignees "x-foo,x-bar" --testers "x-foo,x-bar"
```

- **Utilização**:

```sh
x gt repo pr set [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--assignees` &lt;userlist(separator ,)&gt; | lista de nomes de utilizador dos revisores |
| `--testers` &lt;userlist(separator ,)&gt; | lista de nomes de utilizador dos testadores |
| `--assignees_number` &lt;num&gt; | número de revisores |
| `--testers_number` &lt;num&gt; | número de testadores |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo pr ls

Listar pull requests


- **Utilização**:

```sh
x gt repo pr ls [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--state` &lt;open,merged,closed,all&gt; | estado do pull request |
| `--head` &lt;branch&gt; | ramo de origem |
| `--base` &lt;branch&gt; | ramo de destino |
| `--since` &lt;ISO 8601&gt; | data de atualização desde |
| `--sort` &lt;created,updated...&gt; | forma de ordenação |
| `--direction` &lt;desc,asc&gt; | direção de ordenação |
| `--milestone_number` &lt;id&gt; | ID do marco |
| `--labels` &lt;labels(separator ,)&gt; | filtrar por etiquetas |
| `--page` &lt;num&gt; | página de destino |
| `--per_page` &lt;num&gt; | quantidade de dados por página |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo pr create

Criar pull request


- **Utilização**:

```sh
x gt repo pr create [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--title` &lt;title&gt; | título do pull request |
| `--head` &lt;branch&gt; | ramo de origem |
| `--base` &lt;branch&gt; | ramo de destino |
| `--body` &lt;content&gt; | conteúdo do pull request |
| `--milestone_number` &lt;id&gt; | ID do marco |
| `--labels` &lt;labels(separator ,)&gt; | etiquetas |
| `--issue` &lt;issue_id&gt; | ID da issue relacionada |
| `--assignees` &lt;userlist(separator ,)&gt; | lista de nomes de utilizador dos revisores |
| `--testers` &lt;userlist(separator ,)&gt; | lista de nomes de utilizador dos testadores |
| `--assignees_number` &lt;num&gt; | número de revisores |
| `--testers_number` &lt;num&gt; | número de testadores |
| `--close_related_issue` | fechar a issue relacionada após a fusão |
| `--prune_source_branch` | eliminar o ramo de origem após a fusão |
| `--draft` | definir o PR como rascunho |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo pr edit

Editar pull request


- **Utilização**:

```sh
x gt repo pr edit|ed [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--state` &lt;open,closed&gt; | estado do PR |
| `--title` &lt;title&gt; | título do pull request |
| `--body` &lt;content&gt; | conteúdo do pull request |
| `--milestone_number` &lt;id&gt; | ID do marco |
| `--labels` &lt;labels(separator ,)&gt; | etiquetas |
| `--assignees_number` &lt;num&gt; | número de revisores |
| `--testers_number` &lt;num&gt; | número de testadores |
| `--draft` | definir o PR como rascunho |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo pr info

Mostrar informação do pull request


- **Utilização**:

```sh
x gt repo pr info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo pr log

Listar o registo do pull request


- **Utilização**:

```sh
x gt repo pr log [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--sort` &lt;desc,asc...&gt; | forma de ordenação |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo pr commit

Listar as mensagens de commit do pull request


- **Utilização**:

```sh
x gt repo pr commit [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--json`, `-j` | saída de dados JSON em bruto |
| `--csv` | saída de dados csv |
| `--yml` | saída de dados yml |


### x gt repo pr web

Abrir o pull request no navegador


- **Utilização**:

```sh
x gt repo pr web [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |


### x gt repo pr merge

Fundir pull request


- **Utilização**:

```sh
x gt repo pr merge [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--merge_method` &lt;merge,squash,rebase&gt; | método de fusão |
| `--title` &lt;merge_title&gt; | título da fusão |
| `--description` &lt;desc&gt; | descrição da fusão |
| `--prune_source_branch` | eliminar o ramo de origem |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo pr assign

gestão de revisores de pull requests do repositório


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x gt repo pr assign add](#x-gt-repo-pr-assign-add) | Adicionar revisor |
| [x gt repo pr assign rm](#x-gt-repo-pr-assign-rm) | Remover revisor |
| [x gt repo pr assign reset](#x-gt-repo-pr-assign-reset) | Repor revisor |
| [x gt repo pr assign review](#x-gt-repo-pr-assign-review) | Tratar a aprovação do revisor |


### x gt repo pr assign add

Adicionar revisor


- **Utilização**:

```sh
x gt repo pr assign add [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--assignees` &lt;userlist(separator ,)&gt; | lista de nomes de utilizador dos revisores |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo pr assign rm

Remover revisor


- **Utilização**:

```sh
x gt repo pr assign rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--assignees` &lt;userlist(separator ,)&gt; | lista de nomes de utilizador dos revisores |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo pr assign reset

Repor revisor


- **Utilização**:

```sh
x gt repo pr assign reset [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--reset_all` | repor todos os revisores |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo pr assign review

Tratar a aprovação do revisor


- **Utilização**:

```sh
x gt repo pr assign review [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--force` | forçar |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo pr tester

gestão de testadores de pull requests do repositório


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x gt repo pr tester add](#x-gt-repo-pr-tester-add) | Adicionar responsável de testes |
| [x gt repo pr tester rm](#x-gt-repo-pr-tester-rm) | Remover responsável de testes |
| [x gt repo pr tester reset](#x-gt-repo-pr-tester-reset) | Repor testador |
| [x gt repo pr tester test](#x-gt-repo-pr-tester-test) | Tratar a aprovação dos testes |


### x gt repo pr tester add

Adicionar responsável de testes


- **Utilização**:

```sh
x gt repo pr tester add [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--testers` &lt;userlist(separator ,)&gt; | lista de nomes de utilizador dos testadores |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo pr tester rm

Remover responsável de testes


- **Utilização**:

```sh
x gt repo pr tester rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--testers` &lt;userlist(separator ,)&gt; | lista de nomes de utilizador dos testadores |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo pr tester reset

Repor testador


- **Utilização**:

```sh
x gt repo pr tester reset [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--reset_all` | repor todos os testadores |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo pr tester test

Tratar a aprovação dos testes


- **Utilização**:

```sh
x gt repo pr tester test [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--force` | forçar |
| `--json`, `-j` | saída de dados JSON em bruto |
