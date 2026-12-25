---
url: /pt-pt/mod/gt/repo-issue.md
---
# x gt repo issue

gestão de issues do repositório

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gt repo issue ls](#x-gt-repo-issue-ls) | Listar issues do repositório |
| [x gt repo issue info](#x-gt-repo-issue-info) | Obter os detalhes da issue do repositório |
| [x gt repo issue log](#x-gt-repo-issue-log) | Listar os registos das issues do repositório |
| [x gt repo issue comment](#x-gt-repo-issue-comment) | gestão de comentários de issues |


### x gt repo issue ls

Listar issues do repositório


- **Utilização**:

```sh
x gt repo issue ls [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--direction` &lt;desc,asc&gt; | direção de ordenação |
| `--sort` &lt;created,updated&gt; | forma de ordenação |
| `--state` &lt;all,...&gt; | estado da issue |
| `--labels` &lt;labels(separator ,)&gt; | filtrar por etiquetas |
| `--assignee` &lt;username&gt; | responsável |
| `--creator` &lt;username&gt; | criador |
| `--program` &lt;project_name&gt; | nome do projeto |
| `--page` &lt;num&gt; | página de destino |
| `--per_page` &lt;num&gt; | quantidade de dados por página |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo issue info

Obter os detalhes da issue do repositório


- **Utilização**:

```sh
x gt repo issue info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número da issue (distingue maiúsculas de minúsculas, sem #) |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo issue log

Listar os registos das issues do repositório


- **Utilização**:

```sh
x gt repo issue log [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número da issue (distingue maiúsculas de minúsculas, sem #) |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--sort` &lt;desc,asc&gt; | direção de ordenação |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo issue comment

gestão de comentários de issues


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x gt repo issue comment ls](#x-gt-repo-issue-comment-ls) | Listar todos os comentários |
| [x gt repo issue comment create](#x-gt-repo-issue-comment-create) | Criar comentário |
| [x gt repo issue comment edit](#x-gt-repo-issue-comment-edit) | Editar comentário |
| [x gt repo issue comment rm](#x-gt-repo-issue-comment-rm) | Remover comentário |


### x gt repo issue comment ls

Listar todos os comentários


- **Utilização**:

```sh
x gt repo issue comment ls [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número da issue (distingue maiúsculas de minúsculas, sem #) |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--since` &lt;ISO 8601&gt; | data desde |
| `--order` &lt;asc,desc&gt; | direção de ordenação |
| `--page` &lt;num&gt; | página de destino |
| `--per_page` &lt;num&gt; | quantidade de dados por página |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo issue comment create

Criar comentário


- **Utilização**:

```sh
x gt repo issue comment create [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número da issue (distingue maiúsculas de minúsculas, sem #) |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--body` &lt;body&gt; | O conteúdo do comentário |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo issue comment edit

Editar comentário


- **Utilização**:

```sh
x gt repo issue comment edit|ed [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número da issue (distingue maiúsculas de minúsculas, sem #) |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--body` &lt;body&gt; | O conteúdo do comentário |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo issue comment rm

Remover comentário


- **Utilização**:

```sh
x gt repo issue comment rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número da issue (distingue maiúsculas de minúsculas, sem #) |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
