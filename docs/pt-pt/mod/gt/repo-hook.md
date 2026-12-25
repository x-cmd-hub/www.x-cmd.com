---
url: /pt-pt/mod/gt/repo-hook.md
---
# x gt repo hook

gestão de webhooks do repositório

## Exemplos

Definir os webhooks de push predefinidos do repositório &lt;owner/repo&gt;

```sh
x gt repo hook create --repo <owner/repo> --url <remote url>
```

Definir apenas os webhooks de issues do repositório &lt;owner/repo&gt;

```sh
x gt repo hook create --repo <owner/repo> --url <remote url> --no_push_events --issues_events
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gt repo hook ls](#x-gt-repo-hook-ls) | Listar webhooks do repositório |
| [x gt repo hook create](#x-gt-repo-hook-create) | Criar webhook do repositório |
| [x gt repo hook info](#x-gt-repo-hook-info) | Mostrar informação detalhada do webhook do repositório |
| [x gt repo hook edit](#x-gt-repo-hook-edit) | Editar a configuração do webhook do repositório |
| [x gt repo hook rm](#x-gt-repo-hook-rm) | Remover o webhook do repositório |
| [x gt repo hook test](#x-gt-repo-hook-test) | Testar a ligação ao URL do webhook do repositório |


### x gt repo hook ls

Listar webhooks do repositório


- **Utilização**:

```sh
x gt repo hook ls [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--page` &lt;num&gt; | página de destino |
| `--per_page` &lt;num&gt; | quantidade de dados por página |
| `--json`, `-j` | saída de dados JSON em bruto |
| `--csv` | saída de dados csv |
| `--yml` | saída de dados yml |


### x gt repo hook create

Criar webhook do repositório


- **Exemplos**:

Definir os webhooks de push predefinidos do repositório &lt;owner/repo&gt;

```sh
x gt repo hook create --repo <owner/repo> --url <remote url>
```

Definir apenas os webhooks de issues do repositório &lt;owner/repo&gt;

```sh
x gt repo hook create --repo <owner/repo> --url <remote url> --no_push_events --issues_events
```

- **Utilização**:

```sh
x gt repo hook create [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--url` &lt;url&gt; | URL HTTP remoto |
| `--encryption_type` &lt;password,signkey&gt; | tipo de encriptação |
| `--password` &lt;password&gt; | Pedir um URL com palavra-passe para impedir pedidos maliciosos |
| `--no_push_events` | Desativar o evento de push de código (predefinido: evento de push de código) |
| `--tag_push_events` | Ativar o evento de push de etiqueta |
| `--issues_events` | Ativar o evento de criação/fecho de issues |
| `--note_events` | Ativar o evento de comentário de código/issue |
| `--merge_requests_events` | Ativar o evento de merge request/fusão |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo hook info

Mostrar informação detalhada do webhook do repositório


- **Utilização**:

```sh
x gt repo hook info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID dos webhooks (obtém-se com `x gt repo hook ls`) |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo hook edit

Editar a configuração do webhook do repositório


- **Utilização**:

```sh
x gt repo hook edit|ed [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID dos webhooks (obtém-se com `x gt repo hook ls`) |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--url` &lt;url&gt; | URL HTTP remoto |
| `--encryption_type` &lt;password,signkey&gt; | tipo de encriptação |
| `--password` &lt;password&gt; | Pedir um URL com palavra-passe para impedir pedidos maliciosos |
| `--no_push_events` | Desativar o evento de push de código (predefinido: evento de push de código) |
| `--tag_push_events` | Ativar o evento de push de etiqueta |
| `--issues_events` | Ativar o evento de criação/fecho de issues |
| `--note_events` | Ativar o evento de comentário de código/issue |
| `--merge_requests_events` | Ativar o evento de merge request/fusão |
| `--json`, `-j` | saída de dados JSON em bruto |


### x gt repo hook rm

Remover o webhook do repositório


- **Utilização**:

```sh
x gt repo hook rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID dos webhooks (obtém-se com `x gt repo hook ls`) |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
| `--yes`, `-y` | Ignorar a confirmação de remoção |


### x gt repo hook test

Testar a ligação ao URL do webhook do repositório


- **Utilização**:

```sh
x gt repo hook test [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID dos webhooks (obtém-se com `x gt repo hook ls`) |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositorio&gt; |
