---
url: /pt-pt/mod/gl/repo-hook.md
---
# x gl repo hook

Gerenciamento de hooks do repositório

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gl repo hook ls](#x-gl-repo-hook-ls) | Listar os hooks do repositório |
| [x gl repo hook info](#x-gl-repo-hook-info) | Exibir as informações dos hooks do repositório |
| [x gl repo hook create](#x-gl-repo-hook-create) | Criar um hook do repositório |
| [x gl repo hook edit](#x-gl-repo-hook-edit) | Editar um hook do repositório |
| [x gl repo hook rm](#x-gl-repo-hook-rm) | Remover um hook do repositório |


### x gl repo hook ls

Listar os hooks do repositório


- **Utilização**:

```sh
x gl repo hook ls [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--json`, `-j` | Exibir dados JSON brutos |


### x gl repo hook info

Exibir as informações dos hooks do repositório


- **Exemplos**:

Obter as informações do hook com id 16533 no repositório &lt;owner/repo&gt;

```sh
x gl repo hook info --repo <owner/repo> 16533
```

- **Utilização**:

```sh
x gl repo hook info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O identificador único do hook |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--json`, `-j` | Exibir dados JSON brutos |


### x gl repo hook create

Criar um hook do repositório


- **Exemplos**:

Adicionar um hook com a url &lt;url&gt; para o repositório &lt;owner/repo&gt;

```sh
x gl repo hook create --repo <owner/repo> --url <url>
```

- **Utilização**:

```sh
x gl repo hook create [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--url` | A URL do hook |
| `--token` | Token secreto para validar os payloads recebidos |
| `--push_events_branch_filter` | Disparar o hook em eventos de push apenas para branches correspondentes |
| `--issues_events` | Disparar o hook em eventos de issues |
| `--job_events` | Disparar o hook em eventos de jobs |
| `--note_events` | Disparar o hook em eventos de notas |
| `--push_events` | Disparar o hook em eventos de push |
| `--pipeline_events` | Disparar o hook em eventos de pipeline |
| `--tag_push_events` | Disparar o hook em eventos de push de tags |
| `--wiki_page_events` | Disparar o hook em eventos do wiki |
| `--deployment_events` | Disparar o hook em eventos do wiki |
| `--merge_requests_events` | Disparar o hook em eventos do wiki |
| `--enable_ssl_verification` | Realizar a verificação SSL ao disparar o hook |
| `--confidential_note_events` | Disparar o hook em eventos de notas confidenciais |
| `--confidential_issues_events` | Disparar o hook em eventos de issues confidenciais |
| `--json`, `-j` | Exibir dados JSON brutos |


### x gl repo hook edit

Editar um hook do repositório


- **Exemplos**:

Editar a url do hook com id 16533 no repositório &lt;owner/repo&gt;

```sh
x gl repo hook edit --repo <owner/repo> --url <url> 16533
```

- **Utilização**:

```sh
x gl repo hook edit|ed [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O identificador único do hook |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--url` | A URL do hook |
| `--token` | Token secreto para validar os payloads recebidos |
| `--push_events_branch_filter` | Disparar o hook em eventos de push apenas para branches correspondentes |
| `--issues_events` | Disparar o hook em eventos de issues |
| `--job_events` | Disparar o hook em eventos de jobs |
| `--note_events` | Disparar o hook em eventos de notas |
| `--push_events` | Disparar o hook em eventos de push |
| `--pipeline_events` | Disparar o hook em eventos de pipeline |
| `--releases_events` | Disparar o hook em eventos de versão |
| `--tag_push_events` | Disparar o hook em eventos de push de tags |
| `--wiki_events` | Disparar o hook em eventos do wiki |
| `--deployment_events` | Disparar o hook em eventos do wiki |
| `--merge_requests_events` | Disparar o hook em eventos do wiki |
| `--enable_ssl_verification` | Realizar a verificação SSL ao disparar o hook |
| `--confidential_note_events` | Disparar o hook em eventos de notas confidenciais |
| `--confidential_issues_events` | Disparar o hook em eventos de issues confidenciais |
| `--json`, `-j` | Exibir dados JSON brutos |


### x gl repo hook rm

Remover um hook do repositório


- **Exemplos**:

Remover o merge request com id 16533 no repositório &lt;owner/repo&gt;

```sh
x gl repo hook rm --repo <owner/repo> 16533
```

- **Utilização**:

```sh
x gl repo hook rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O identificador único do hook |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; ou .id=&lt;repo_id&gt; |
| `--yes`, `-y` | Ignorar a confirmação de remoção |
