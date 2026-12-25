---
url: /pt-pt/mod/gt/issue.md
---
# x gt issue

Gestão de issues

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gt issue ls](#x-gt-issue-ls) | Listar issues |
| [x gt issue info](#x-gt-issue-info) | Obter informações do issue |
| [x gt issue create](#x-gt-issue-create) | Criar issue |
| [x gt issue edit](#x-gt-issue-edit) | Editar issue |


### x gt issue ls

Listar issues por proprietário



`x gt issue ls` é um comando composto por vários comandos para uso conveniente
* `x gt user issue`
* `x gt repo issue ls`
* `x gt enterprise issue ls`

Se precisares de mais opções de controlo ou de usar em scripts, usa-os


- **Exemplos**:

Listar os issues do utilizador atual

```sh
x gt issue ls
```

Listar os issues do repositório &lt;owner/repo&gt;

```sh
x gt issue ls <owner/repo>
```

Listar os issues da empresa &lt;enterprise_address&gt;

```sh
x gt issue ls <enterprise_address>
```

- **Utilização**:

```sh
x gt issue ls [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho do proprietário(enterprise&#124;owner/repo) [opcional: usar o utilizador atual] |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--direction` &lt;asc,desc&gt; | Direção de ordenação |
| `--state` &lt;open,progressing,closed,rejected&gt; | Estado do issue |
| `--labels` &lt;label(separator ,)&gt; | Filtro de etiquetas |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Quantidade de dados por página |
| `--json`, `-j` | Saída de dados JSON em bruto |


### x gt issue info

Obter informações do issue



`x gt issue info` é um comando composto por vários comandos para uso conveniente
* `x gt repo issue info`
* `x gt enterprise issue info`

Se precisares de mais opções de controlo ou de usar em scripts, usa-os


- **Exemplos**:

Obter as informações do issue &lt;issue_number&gt; do repositório &lt;owner&gt;/&lt;repo&gt;

```sh
x gt issue info --owner <owner>/<repo> <issue_number>
```

Obter as informações do issue &lt;issue_number&gt; do repositório &lt;owner&gt;/&lt;repo&gt;

```sh
x gt issue info <owner>/<repo>/<issue_number>
```

Obter as informações do issue &lt;issue_number&gt; da empresa &lt;enterprise_address&gt;

```sh
x gt issue info --owner <enterprise_address> <issue_number>
```

Obter as informações do issue &lt;issue_number&gt; da empresa &lt;enterprise_address&gt;

```sh
x gt issue info <enterprise_address>/<issue_number>
```

- **Utilização**:

```sh
x gt issue info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do issue (distingue maiúsculas de minúsculas, sem #) |


### x gt issue create

Criar issue


- **Utilização**:

```sh
x gt issue create [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--owner` &lt;path&gt; | Fornecer o nome do proprietário (enterprise,ownerPath/RepoPath) |
| `--title` &lt;title&gt; | Título do issue |
| `--body` &lt;str&gt; | descrição do issue (suporta markdown) |
| `--type` &lt;issue_type&gt; | tipo de issue personalizado (o tipo predefinido da empresa é «Tarefa») |
| `--assignee` &lt;user_login&gt; | responsável do issue |
| `--collaborators` &lt;user_login(separator ,)&gt; | colaboradores do issue |
| `--milestone` &lt;id&gt; | ID do marco |
| `--labels` &lt;label(separator ,)&gt; | rótulos do issue |
| `--program` &lt;id&gt; | ID do projeto |
| `--security` | Marcar como issue privado |
| `--json`, `-j` | Saída de dados JSON em bruto |


### x gt issue edit

Editar issue


- **Exemplos**:

Alterar o estado do issue &lt;issue_number&gt; da empresa &lt;enterprise_address&gt; para em curso

```sh
x gt issue edit --owner <enterprise_address> --state progressing <issue_number>
```

- **Utilização**:

```sh
x gt issue edit|ed [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do issue (distingue maiúsculas de minúsculas, sem #) |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--owner` &lt;path&gt; | Fornecer o nome do proprietário (enterprise,ownerPath/RepoPath) |
| `--state` &lt;open,progressing,closed&gt; | Estado do issue |
| `--title` &lt;title&gt; | Título do issue |
| `--body` &lt;str&gt; | descrição do issue (suporta markdown) |
| `--type` &lt;issue_type&gt; | tipo de issue personalizado (o tipo predefinido da empresa é «Tarefa») |
| `--assignee` &lt;user_login&gt; | responsável do issue |
| `--collaborators` &lt;user_login(separator ,)&gt; | colaboradores do issue |
| `--milestone` &lt;id&gt; | ID do marco |
| `--labels` &lt;label(separator ,)&gt; | rótulos do issue |
| `--program` &lt;id&gt; | ID do projeto |
| `--security` | Marcar como issue privado |
| `--json`, `-j` | Saída de dados JSON em bruto |
