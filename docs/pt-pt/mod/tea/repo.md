---
url: /pt-pt/mod/tea/repo.md
---
# x tea repo

gestão de repositórios

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x tea repo ls](#x-tea-repo-ls) | Interface interativa para mostrar repositórios por proprietário |
| [x tea repo ll](#x-tea-repo-ll) | A tabela do terminal mostra repositórios por proprietário |
| [x tea repo info](#x-tea-repo-info) | Mostrar informações do repositório |
| [x tea repo cl](#x-tea-repo-cl) | Clonar o repositório |
| [x tea repo create](#x-tea-repo-create) | Criar repositório |
| [x tea repo edit](#x-tea-repo-edit) | Editar a configuração do repositório |
| [x tea repo tag](#x-tea-repo-tag) | Listar as tags do repositório |
| [x tea repo team](#x-tea-repo-team) | Listar as equipas do repositório |
| [x tea repo rm](#x-tea-repo-rm) | Remover o repositório |
| [x tea repo collaborator](#x-tea-repo-collaborator) | Gestão de colaboradores do repositório |
| [x tea repo branch](#x-tea-repo-branch) | Gestão de branches do repositório |
| [x tea repo pr](#x-tea-repo-pr) | Gestão de pull requests do repositório |
| [x tea repo hook](#x-tea-repo-hook) | Gestão de webhooks do repositório |
| [x tea repo release](#x-tea-repo-release) | Gestão de releases do repositório |


### x tea repo ls

Interface interativa para mostrar repositórios por proprietário



`x tea repo ls` é um açúcar sintático que combina vários comandos para uma utilização conveniente
* `x tea user repo ls`
* `x tea org repo ls`



Se precisares de mais opções de controlo, usa-os diretamente


- **Exemplos**:

Saída em forma de lista dos repositórios do utilizador atual

```sh
x tea repo ls
```

Listar os repositórios da organização através de uma interface interativa

```sh
x tea repo ls <org_path>
```

- **Utilização**:

```sh
x tea repo ls
```

### x tea repo ll

A tabela do terminal mostra repositórios por proprietário


- **Utilização**:

```sh
x tea repo ll
```

### x tea repo info

Mostrar informações do repositório


- **Utilização**:

```sh
x tea repo info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositório&gt; |


### x tea repo cl

Clonar o repositório


- **Utilização**:

```sh
x tea repo cl|clone <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;owner&gt;/&lt;repo&gt; |


### x tea repo create

Criar repositório



`x tea repo create` é um açúcar sintático que combina vários comandos para uma utilização conveniente
* `x tea user repo create`
* `x tea org repo create`

Se precisares de mais opções de controlo ou de os usar em scripts, usa-os diretamente


- **Exemplos**:

Criar um repositório público chamado x-cmd

```sh
x tea repo create --access public x-cmd
```

- **Utilização**:

```sh
x tea repo create <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x tea repo edit

Editar a configuração do repositório


- **Exemplos**:

Mudar o repositório x-cmd para um repositório privado

```sh
x tea repo edit --access private user/x-cmd
```

Mudar o nome do repositório "x-cmd" para "myrepo"

```sh
x tea repo edit --name myrepo user/x-cmd
```

- **Utilização**:

```sh
x tea repo edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;caminho_do_proprietário&gt;/&lt;caminho_do_repositório&gt; |


### x tea repo tag

Listar as tags do repositório


- **Utilização**:

```sh
x tea repo tag
```

### x tea repo team

Listar as equipas do repositório


- **Utilização**:

```sh
x tea repo team
```

### x tea repo rm

Remover o repositório


- **Utilização**:

```sh
x tea repo rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositório&gt; |


### x tea repo collaborator

Gestão de colaboradores do repositório


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x tea repo collaborator ls](#x-tea-repo-collaborator-ls) | A interface interativa mostra os colaboradores do repositório |
| [x tea repo collaborator ll](#x-tea-repo-collaborator-ll) | A tabela do terminal mostra os colaboradores do repositório |
| [x tea repo collaborator add](#x-tea-repo-collaborator-add) | Adicionar colaborador ao repositório |
| [x tea repo collaborator edit](#x-tea-repo-collaborator-edit) | Editar a função do colaborador do repositório |
| [x tea repo collaborator rm](#x-tea-repo-collaborator-rm) | Remover colaborador do repositório |


### x tea repo collaborator ls

A interface interativa mostra os colaboradores do repositório


- **Exemplos**:

Listar os colaboradores do repositório &lt;owner&gt;/&lt;repo&gt; com interface interativa

```sh
x tea repo collaborator ls --repo <owner>/<repo>
```

- **Utilização**:

```sh
x tea repo collaborator|c ls [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | '&lt;caminho_do_proprietário&gt;/&lt;caminho_do_repositório&gt;' |
| `--page` &lt;num&gt; | página de destino |
| `--limit` &lt;num&gt; | número de dados por página |
| `--json`, `-j` | saída de dados JSON em bruto |
| `--csv` | saída de dados csv |
| `--yml` | saída de dados yml |


### x tea repo collaborator ll

A tabela do terminal mostra os colaboradores do repositório


- **Exemplos**:

Listar os colaboradores do repositório &lt;owner&gt;/&lt;repo&gt; com tabela de terminal

```sh
x tea repo collaborator ll --repo <owner>/<repo>
```

- **Utilização**:

```sh
x tea repo collaborator|c ll [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | '&lt;caminho_do_proprietário&gt;/&lt;caminho_do_repositório&gt;' |
| `--page` &lt;num&gt; | página de destino |
| `--limit` &lt;num&gt; | número de dados por página |
| `--json`, `-j` | saída de dados JSON em bruto |
| `--csv` | saída de dados csv |
| `--yml` | saída de dados yml |


### x tea repo collaborator add

Adicionar colaborador ao repositório


- **Exemplos**:

Adicionar o colaborador &lt;user&gt; a &lt;org&gt;/&lt;repo&gt;. E a permissão é push

```sh
x tea repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Utilização**:

```sh
x tea repo collaborator|c add <#1> <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho de login do utilizador |
| `#n` |  |


### x tea repo collaborator edit

Editar a função do colaborador do repositório


- **Utilização**:

```sh
x tea repo collaborator|c edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho de login do utilizador |


### x tea repo collaborator rm

Remover colaborador do repositório


- **Utilização**:

```sh
x tea repo collaborator|c rm <#1> <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho de login do utilizador |
| `#n` |  |


### x tea repo branch

Gestão de branches do repositório


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x tea repo branch ls](#x-tea-repo-branch-ls) | A interface interativa mostra os branches do repositório |
| [x tea repo branch ll](#x-tea-repo-branch-ll) | A tabela do terminal mostra os branches do repositório |
| [x tea repo branch info](#x-tea-repo-branch-info) | Mostrar as informações detalhadas do branch |
| [x tea repo branch create](#x-tea-repo-branch-create) | Criar branch do repositório |
| [x tea repo branch default](#x-tea-repo-branch-default) | Configurar o branch predefinido do repositório |


### x tea repo branch ls

A interface interativa mostra os branches do repositório


- **Exemplos**:

Com uma interface interativa, listar todos os branches do repositório x-cmd/x-cmd

```sh
x tea repo branch ls -r x-cmd/x-cmd
```

- **Utilização**:

```sh
x tea repo branch ls
```

### x tea repo branch ll

A tabela do terminal mostra os branches do repositório


- **Exemplos**:

Com uma tabela de terminal, listar todos os branches do repositório x-cmd/x-cmd

```sh
x tea repo branch ll -r x-cmd/x-cmd
```

- **Utilização**:

```sh
x tea repo branch ll
```

### x tea repo branch info

Mostrar as informações detalhadas do branch


- **Exemplos**:

Listar os detalhes do branch main no repositório x-cmd/x-cmd

```sh
x tea repo branch info --repo x-cmd/x-cmd main
```

- **Utilização**:

```sh
x tea repo branch info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do branch |


### x tea repo branch create

Criar branch do repositório


- **Utilização**:

```sh
x tea repo branch create
```

### x tea repo branch default

Configurar o branch predefinido do repositório


- **Utilização**:

```sh
x tea repo branch default <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do branch |


### x tea repo pr

Gestão de pull requests do repositório


- **Exemplos**:

Listar os pull requests com estado aberto

```sh
x tea repo pr ls --state open --repo <owner/repo>
```

Criar um pull request no repositório x-cmd/x-cmd com o título "The bug is fixed"

```sh
x tea repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x tea repo pr ls](#x-tea-repo-pr-ls) | Listar pull requests |
| [x tea repo pr create](#x-tea-repo-pr-create) | Criar pull request |
| [x tea repo pr edit](#x-tea-repo-pr-edit) | Editar pull request |
| [x tea repo pr info](#x-tea-repo-pr-info) | Mostrar informações do pull request |
| [x tea repo pr merge](#x-tea-repo-pr-merge) | Fazer merge de pull request |
| [x tea repo pr view](#x-tea-repo-pr-view) | Usar o navegador para abrir o pull request |


### x tea repo pr ls

Listar pull requests


- **Exemplos**:

Listar pull requests com estado aberto

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

- **Utilização**:

```sh
x tea repo pr ls [OPTIONS] [FLAGS]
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


### x tea repo pr create

Criar pull request


- **Exemplos**:

Criou um pull request no repositório x-cmd/x-cmd com o título "The bug is fixed"

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Utilização**:

```sh
x tea repo pr create [FLAGS]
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


### x tea repo pr edit

Editar pull request


- **Utilização**:

```sh
x tea repo pr edit|ed [OPTIONS] [FLAGS] <#1>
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


### x tea repo pr info

Mostrar informações do pull request


- **Utilização**:

```sh
x tea repo pr info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


### x tea repo pr merge

Fazer merge de pull request


- **Exemplos**:

Fazer squash merge do pull request &lt;pr_number&gt; em &lt;owner/repo&gt;

```sh
x fjo repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Utilização**:

```sh
x tea repo pr merge [OPTIONS] [FLAGS] <#1>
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


### x tea repo pr view

Usar o navegador para abrir o pull request


- **Utilização**:

```sh
x tea repo pr view <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


### x tea repo hook

Gestão de webhooks do repositório


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x tea repo hook ls](#x-tea-repo-hook-ls) | Listar os webhooks do repositório |
| [x tea repo hook create](#x-tea-repo-hook-create) | Criar um webhook do repositório |
| [x tea repo hook edit](#x-tea-repo-hook-edit) | Editar a configuração do webhook do repositório |
| [x tea repo hook info](#x-tea-repo-hook-info) | Mostrar informações detalhadas do webhook do repositório |
| [x tea repo hook rm](#x-tea-repo-hook-rm) | Remover o webhook do repositório |


### x tea repo hook ls

Listar os webhooks do repositório


- **Utilização**:

```sh
x tea repo hook ls
```

### x tea repo hook create

Criar um webhook do repositório


- **Utilização**:

```sh
x tea repo hook create [OPTIONS] [FLAGS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--content_type` &lt;content_type&gt; |  | content_type do pedido |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_proprietário&gt;/&lt;caminho_do_repositório&gt; |
| `--url` &lt;url&gt; | O URL para o qual os payloads serão entregues |
| `--type` &lt;type&gt; | tipos de webhook |
| `--events` &lt;events(separator ,)&gt; | eventos que acionam o hook |
| `--branch_filter` &lt;string&gt; | filtro de branches |
| `--authorization_header` &lt;string&gt; | cabeçalho de autorização |
| `--active` | Determina se as notificações são enviadas quando o webhook é acionado |
| `--json`, `-j` | apresentar os dados JSON em bruto |


### x tea repo hook edit

Editar a configuração do webhook do repositório


- **Utilização**:

```sh
x tea repo hook edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID dos webhooks |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--content_type` &lt;content_type&gt; |  | Content_type do pedido |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_proprietário&gt;/&lt;caminho_do_repositório&gt; |
| `--url` &lt;url&gt; | O URL para o qual os payloads serão entregues |
| `--events` &lt;events(separator ,)&gt; | eventos que acionam o hook |
| `--branch_filter` &lt;string&gt; | filtro de branch |
| `--authorization_header` &lt;string&gt; | cabeçalho de autorização |
| `--active` | Determina se as notificações são enviadas quando o webhook é acionado |
| `--json`, `-j` | mostrar dados JSON em bruto |


### x tea repo hook info

Mostrar informações detalhadas do webhook do repositório


- **Utilização**:

```sh
x tea repo hook info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de webhooks |


### x tea repo hook rm

Remover o webhook do repositório


- **Utilização**:

```sh
x tea repo hook rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de webhooks |


### x tea repo release

Gestão de releases do repositório


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x tea repo release ls](#x-tea-repo-release-ls) | Listar versões do repositório |
| [x tea repo release create](#x-tea-repo-release-create) | Criar versão do repositório |
| [x tea repo release rm](#x-tea-repo-release-rm) | Remover versão do repositório |
| [x tea repo release edit](#x-tea-repo-release-edit) | Atualizar informações da versão |
| [x tea repo release info](#x-tea-repo-release-info) | Mostrar informações detalhadas do repositório |
| [x tea repo release latest](#x-tea-repo-release-latest) | Mostrar a versão mais recente |
| [x tea repo release attachment](#x-tea-repo-release-attachment) | Gestão de anexos de versões do repositório |


### x tea repo release ls

Listar versões do repositório


- **Exemplos**:

Listar todas as versões lançadas do x-cmd

```sh
x tea repo release ls -r x-cmd/x-cmd
```

- **Utilização**:

```sh
x tea repo release ls
```

### x tea repo release create

Criar versão do repositório


- **Utilização**:

```sh
x tea repo release create [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_espaço&gt;/&lt;caminho_repositório&gt; |
| `--tag` &lt;tag_name&gt; | Indique o nome da etiqueta |
| `--name` &lt;release_name&gt; | Nome da versão |
| `--body` &lt;release_desc&gt; | Descrição da versão |
| `--target_commitish` &lt;target_commitish&gt; | Ramo da versão |
| `--draft` | Indica se é um rascunho |
| `--prerelease` | Indica se é uma versão preliminar |
| `--json`, `-j` | Emitir dados JSON em bruto |


### x tea repo release rm

Remover versão do repositório


- **Utilização**:

```sh
x tea repo release rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da versão |


### x tea repo release edit

Atualizar informações da versão


- **Utilização**:

```sh
x tea repo release edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da versão |


### x tea repo release info

Mostrar informações detalhadas do repositório


- **Utilização**:

```sh
x tea repo release info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da release |


### x tea repo release latest

Mostrar a versão mais recente


- **Utilização**:

```sh
x tea repo release latest
```

### x tea repo release attachment

Gestão de anexos de versões do repositório


- **Exemplos**:

Listar os anexos da versão &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x tea repo release attachment ls --repo <owner/repo> --release_id <release_id>
```

Enviar o ficheiro &lt;file_path&gt; como anexo da versão &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x tea repo release attachment upload --repo <owner/repo> --release_id <release_id> <file_path>
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x tea repo release attachment ls](#x-tea-repo-release-attachment-ls) | Listar anexos das versões do repositório |
| [x tea repo release attachment info](#x-tea-repo-release-attachment-info) | Obter informações de um anexo de versão do repositório |
| [x tea repo release attachment upload](#x-tea-repo-release-attachment-upload) | Enviar um anexo de versão do repositório |
| [x tea repo release attachment edit](#x-tea-repo-release-attachment-edit) | Editar informações dos anexos de versões do repositório |
| [x tea repo release attachment rm](#x-tea-repo-release-attachment-rm) | Eliminar um anexo de versão do repositório |
| [x tea repo release attachment download](#x-tea-repo-release-attachment-download) | Descarregar os recursos anexos especificados do repositório |
| [x tea repo release attachment downloadall](#x-tea-repo-release-attachment-downloadall) | Descarregar todos os recursos anexos da versão especificada |


### x tea repo release attachment ls

Listar anexos das versões do repositório


- **Utilização**:

```sh
x tea repo release attachment|asset ls
```

### x tea repo release attachment info

Obter informações de um anexo de versão do repositório


- **Utilização**:

```sh
x tea repo release attachment|asset info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo |


### x tea repo release attachment upload

Enviar um anexo de versão do repositório


- **Utilização**:

```sh
x tea repo release attachment|asset upload <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do ficheiro anexo a ser enviado, stdin '-' |


### x tea repo release attachment edit

Editar informações dos anexos de versões do repositório


- **Utilização**:

```sh
x tea repo release attachment|asset edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo |


### x tea repo release attachment rm

Eliminar um anexo de versão do repositório


- **Utilização**:

```sh
x tea repo release attachment|asset rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo |


### x tea repo release attachment download

Descarregar os recursos anexos especificados do repositório


- **Utilização**:

```sh
x tea repo release attachment|asset download <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo |


### x tea repo release attachment downloadall

Descarregar todos os recursos anexos da versão especificada


- **Utilização**:

```sh
x tea repo release attachment|asset downloadall <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da release |
