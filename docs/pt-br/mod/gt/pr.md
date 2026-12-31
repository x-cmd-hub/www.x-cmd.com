---
url: /pt-br/mod/gt/pr.md
---
# x gt pr

Gerenciamento de pull requests

## Exemplo

Lista os PRs abertos de &lt;owner/repo&gt;

```sh
x gt pr ls --repo <owner/repo>
```

Revisão aprovada, testes aprovados, mesclar por squash o PR &lt;pr_number&gt; em &lt;owner/repo&gt;

```sh
x gt pr assign review --repo <owner/repo> <pr_number>
x gt pr tester test --repo <owner/repo> <pr_number>
x gt pr merge --repo <owner/repo> --merge_method squash <pr_number>

```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gt pr set](#x-gt-pr-set) | Configurar revisores e testadores do repositório |
| [x gt pr ls](#x-gt-pr-ls) | Listar pull requests |
| [x gt pr create](#x-gt-pr-create) | Criar pull request |
| [x gt pr edit](#x-gt-pr-edit) | Editar pull request |
| [x gt pr info](#x-gt-pr-info) | Mostrar informações do pull request |
| [x gt pr log](#x-gt-pr-log) | Listar o log do pull request |
| [x gt pr commit](#x-gt-pr-commit) | Listar as mensagens de commit do pull request |
| [x gt pr browse](#x-gt-pr-browse) | Abrir o pull request no navegador |
| [x gt pr merge](#x-gt-pr-merge) | Fazer merge do pull request |
| [x gt pr assign](#x-gt-pr-assign) | Gerenciamento de revisores de pull request do repositório |
| [x gt pr tester](#x-gt-pr-tester) | Gerenciamento de testadores de pull request do repositório |


### x gt pr set

Configurar revisores e testadores do repositório


- **Exemplo**:

Definir x-foo e x-bar como revisores e testadores do repositório &lt;owner/repo&gt;

```sh
x gt repo pr set --repo <owner/repo> --assignees "x-foo,x-bar" --testers "x-foo,x-bar"
```

- **Uso**:

```sh
x gt pr set [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--assignees` &lt;userlist(separator ,)&gt; | Lista de nomes de usuário dos revisores |
| `--testers` &lt;userlist(separator ,)&gt; | Lista de nomes de usuário dos testadores |
| `--assignees_number` &lt;num&gt; | Número de revisores |
| `--testers_number` &lt;num&gt; | Número de testadores |
| `--json`, `-j` | Saída de dados JSON brutos |


### x gt pr ls

Listar pull requests


- **Uso**:

```sh
x gt pr ls [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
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
| `--json`, `-j` | Saída de dados JSON brutos |
| `--csv` | Saída de dados CSV brutos |
| `--yml` | Saída de dados YML brutos |


### x gt pr create

Criar pull request


- **Uso**:

```sh
x gt pr create [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--title` &lt;title&gt; | Título do pull request |
| `--head` &lt;branch&gt; | Ramo de origem |
| `--base` &lt;branch&gt; | Ramo de destino |
| `--body` &lt;content&gt; | Conteúdo do pull request |
| `--milestone_number` &lt;id&gt; | ID do marco |
| `--labels` &lt;labels(separator ,)&gt; | Labels |
| `--issue` &lt;issue_id&gt; | ID da issue relacionada |
| `--assignees` &lt;userlist(separator ,)&gt; | Lista de nomes de usuário dos revisores |
| `--testers` &lt;userlist(separator ,)&gt; | Lista de nomes de usuário dos testadores |
| `--assignees_number` &lt;num&gt; | Número de revisores |
| `--testers_number` &lt;num&gt; | Número de testadores |
| `--close_related_issue` | Fechar a issue relacionada após o merge |
| `--prune_source_branch` | Excluir o ramo de origem após o merge |
| `--draft` | Marcar o PR como rascunho |
| `--squash` | Fazer merge squash do PR |
| `--json`, `-j` | Saída de dados JSON brutos |


### x gt pr edit

Editar pull request


- **Uso**:

```sh
x gt pr edit|ed [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--state` &lt;open,closed&gt; | Estado do pull request |
| `--title` &lt;title&gt; | Título do pull request |
| `--body` &lt;content&gt; | Conteúdo do pull request |
| `--milestone_number` &lt;id&gt; | ID do marco |
| `--labels` &lt;labels(separator ,)&gt; | Labels |
| `--assignees_number` &lt;num&gt; | Número de revisores |
| `--testers_number` &lt;num&gt; | Número de testadores |
| `--draft` | Marcar o PR como rascunho |
| `--squash` | Fazer merge squash do PR |
| `--json`, `-j` | Saída de dados JSON brutos |


### x gt pr info

Mostrar informações do pull request


- **Uso**:

```sh
x gt pr info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |


### x gt pr log

Listar o log do pull request


- **Uso**:

```sh
x gt pr log <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |


### x gt pr commit

Listar as mensagens de commit do pull request


- **Uso**:

```sh
x gt pr commit <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |


### x gt pr browse

Abrir o pull request no navegador


- **Uso**:

```sh
x gt pr browse|b <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |


### x gt pr merge

Fazer merge do pull request


- **Uso**:

```sh
x gt pr merge [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--merge_method` &lt;merge,squash,rebase&gt; | Método de merge |
| `--title` &lt;merge_title&gt; | Título do merge |
| `--description` &lt;desc&gt; | Descrição do merge |
| `--prune_source_branch` | Excluir o ramo de origem |
| `--json`, `-j` | Saída de dados JSON brutos |


### x gt pr assign

Gerenciamento de revisores de pull request do repositório


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x gt pr assign add](#x-gt-pr-assign-add) | Adicionar revisor |
| [x gt pr assign rm](#x-gt-pr-assign-rm) | Remover revisor |
| [x gt pr assign reset](#x-gt-pr-assign-reset) | Redefinir revisores |
| [x gt pr assign review](#x-gt-pr-assign-review) | Gerenciar aprovação do revisor |


### x gt pr assign add

Adicionar revisor


- **Uso**:

```sh
x gt pr assign add <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |


### x gt pr assign rm

Remover revisor


- **Uso**:

```sh
x gt pr assign rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |


### x gt pr assign reset

Redefinir revisores


- **Uso**:

```sh
x gt pr assign reset <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |


### x gt pr assign review

Gerenciar aprovação do revisor


- **Uso**:

```sh
x gt pr assign review <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |


### x gt pr tester

Gerenciamento de testadores de pull request do repositório


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x gt pr tester add](#x-gt-pr-tester-add) | Adicionar testador |
| [x gt pr tester rm](#x-gt-pr-tester-rm) | Remover testador |
| [x gt pr tester reset](#x-gt-pr-tester-reset) | Redefinir testadores |
| [x gt pr tester test](#x-gt-pr-tester-test) | Gerenciar aprovação dos testes |


### x gt pr tester add

Adicionar testador


- **Uso**:

```sh
x gt pr tester add <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |


### x gt pr tester rm

Remover testador


- **Uso**:

```sh
x gt pr tester rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |


### x gt pr tester reset

Redefinir testadores


- **Uso**:

```sh
x gt pr tester reset <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |


### x gt pr tester test

Gerenciar aprovação dos testes


- **Uso**:

```sh
x gt pr tester test <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Número do PR |
