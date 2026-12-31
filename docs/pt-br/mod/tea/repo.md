---
url: /pt-br/mod/tea/repo.md
---
# x tea repo

gerenciamento de repositórios

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x tea repo ls](#x-tea-repo-ls) | Interface interativa para mostrar repositórios por proprietário |
| [x tea repo ll](#x-tea-repo-ll) | A tabela do terminal mostra repositórios por proprietário |
| [x tea repo info](#x-tea-repo-info) | Mostrar informações do repositório |
| [x tea repo cl](#x-tea-repo-cl) | Clonar o repositório |
| [x tea repo create](#x-tea-repo-create) | Criar repositório |
| [x tea repo edit](#x-tea-repo-edit) | Editar a configuração do repositório |
| [x tea repo tag](#x-tea-repo-tag) | Listar as tags do repositório |
| [x tea repo team](#x-tea-repo-team) | Listar as equipes do repositório |
| [x tea repo rm](#x-tea-repo-rm) | Remover o repositório |
| [x tea repo collaborator](#x-tea-repo-collaborator) | Gerenciamento de colaboradores do repositório |
| [x tea repo branch](#x-tea-repo-branch) | Gerenciamento de branches do repositório |
| [x tea repo pr](#x-tea-repo-pr) | Gerenciamento de pull requests do repositório |
| [x tea repo hook](#x-tea-repo-hook) | Gerenciamento de webhooks do repositório |
| [x tea repo release](#x-tea-repo-release) | Gerenciamento de releases do repositório |


### x tea repo ls

Interface interativa para mostrar repositórios por proprietário



`x tea repo ls` é um açúcar sintático que combina vários comandos para uso conveniente
* `x tea user repo ls`
* `x tea org repo ls`



Se precisar de mais opções de controle, por favor use-as diretamente


- **Exemplo**:

Saída em forma de lista dos repositórios do usuário atual

```sh
x tea repo ls
```

Listar os repositórios da organização usando uma interface interativa

```sh
x tea repo ls <org_path>
```

- **Uso**:

```sh
x tea repo ls
```

### x tea repo ll

A tabela do terminal mostra repositórios por proprietário


- **Uso**:

```sh
x tea repo ll
```

### x tea repo info

Mostrar informações do repositório


- **Uso**:

```sh
x tea repo info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositório&gt; |


### x tea repo cl

Clonar o repositório


- **Uso**:

```sh
x tea repo cl|clone <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;owner&gt;/&lt;repo&gt; |


### x tea repo create

Criar repositório



`x tea repo create` é um açúcar sintático que combina vários comandos para uso conveniente
* `x tea user repo create`
* `x tea org repo create`

Se precisar de mais opções de controle ou de usar em scripts, por favor use-as diretamente


- **Exemplo**:

Criar um repositório público chamado x-cmd

```sh
x tea repo create --access public x-cmd
```

- **Uso**:

```sh
x tea repo create <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x tea repo edit

Editar a configuração do repositório


- **Exemplo**:

Mudar o repositório x-cmd para um repositório privado

```sh
x tea repo edit --access private user/x-cmd
```

Renomear o repositório "x-cmd" para "myrepo"

```sh
x tea repo edit --name myrepo user/x-cmd
```

- **Uso**:

```sh
x tea repo edit|ed <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;caminho_do_proprietário&gt;/&lt;caminho_do_repositório&gt; |


### x tea repo tag

Listar as tags do repositório


- **Uso**:

```sh
x tea repo tag
```

### x tea repo team

Listar as equipes do repositório


- **Uso**:

```sh
x tea repo team
```

### x tea repo rm

Remover o repositório


- **Uso**:

```sh
x tea repo rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositório&gt; |


### x tea repo collaborator

Gerenciamento de colaboradores do repositório


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x tea repo collaborator ls](#x-tea-repo-collaborator-ls) | A interface interativa mostra os colaboradores do repositório |
| [x tea repo collaborator ll](#x-tea-repo-collaborator-ll) | A tabela do terminal mostra os colaboradores do repositório |
| [x tea repo collaborator add](#x-tea-repo-collaborator-add) | Adicionar colaborador ao repositório |
| [x tea repo collaborator edit](#x-tea-repo-collaborator-edit) | Editar a função do colaborador do repositório |
| [x tea repo collaborator rm](#x-tea-repo-collaborator-rm) | Remover colaborador do repositório |


### x tea repo collaborator ls

A interface interativa mostra os colaboradores do repositório


- **Exemplo**:

Listar os colaboradores do repositório &lt;owner&gt;/&lt;repo&gt; com interface interativa

```sh
x tea repo collaborator ls --repo <owner>/<repo>
```

- **Uso**:

```sh
x tea repo collaborator|c ls [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | '&lt;caminho_do_proprietário&gt;/&lt;caminho_do_repositório&gt;' |
| `--page` &lt;num&gt; | página de destino |
| `--limit` &lt;num&gt; | número de dados por página |
| `--json`, `-j` | saída de dados JSON brutos |
| `--csv` | saída de dados csv |
| `--yml` | saída de dados yml |


### x tea repo collaborator ll

A tabela do terminal mostra os colaboradores do repositório


- **Exemplo**:

Listar os colaboradores do repositório &lt;owner&gt;/&lt;repo&gt; com tabela de terminal

```sh
x tea repo collaborator ll --repo <owner>/<repo>
```

- **Uso**:

```sh
x tea repo collaborator|c ll [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | '&lt;caminho_do_proprietário&gt;/&lt;caminho_do_repositório&gt;' |
| `--page` &lt;num&gt; | página de destino |
| `--limit` &lt;num&gt; | número de dados por página |
| `--json`, `-j` | saída de dados JSON brutos |
| `--csv` | saída de dados csv |
| `--yml` | saída de dados yml |


### x tea repo collaborator add

Adicionar colaborador ao repositório


- **Exemplo**:

Adicionar o colaborador &lt;user&gt; a &lt;org&gt;/&lt;repo&gt;. E a permissão é push

```sh
x tea repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Uso**:

```sh
x tea repo collaborator|c add <#1> <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho de login do usuário |
| `#n` |  |


### x tea repo collaborator edit

Editar a função do colaborador do repositório


- **Uso**:

```sh
x tea repo collaborator|c edit|ed <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho de login do usuário |


### x tea repo collaborator rm

Remover colaborador do repositório


- **Uso**:

```sh
x tea repo collaborator|c rm <#1> <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho de login do usuário |
| `#n` |  |


### x tea repo branch

Gerenciamento de branches do repositório


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x tea repo branch ls](#x-tea-repo-branch-ls) | A interface interativa mostra os branches do repositório |
| [x tea repo branch ll](#x-tea-repo-branch-ll) | A tabela do terminal mostra os branches do repositório |
| [x tea repo branch info](#x-tea-repo-branch-info) | Mostrar as informações detalhadas do branch |
| [x tea repo branch create](#x-tea-repo-branch-create) | Criar branch do repositório |
| [x tea repo branch default](#x-tea-repo-branch-default) | Configurar o branch padrão do repositório |


### x tea repo branch ls

A interface interativa mostra os branches do repositório


- **Exemplo**:

Usando uma interface interativa, listar todos os branches do repositório x-cmd/x-cmd

```sh
x tea repo branch ls -r x-cmd/x-cmd
```

- **Uso**:

```sh
x tea repo branch ls
```

### x tea repo branch ll

A tabela do terminal mostra os branches do repositório


- **Exemplo**:

Usando uma tabela de terminal, listar todos os branches do repositório x-cmd/x-cmd

```sh
x tea repo branch ll -r x-cmd/x-cmd
```

- **Uso**:

```sh
x tea repo branch ll
```

### x tea repo branch info

Mostrar as informações detalhadas do branch


- **Exemplo**:

Listar os detalhes do branch main no repositório x-cmd/x-cmd

```sh
x tea repo branch info --repo x-cmd/x-cmd main
```

- **Uso**:

```sh
x tea repo branch info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do branch |


### x tea repo branch create

Criar branch do repositório


- **Uso**:

```sh
x tea repo branch create
```

### x tea repo branch default

Configurar o branch padrão do repositório


- **Uso**:

```sh
x tea repo branch default <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do branch |


### x tea repo pr

Gerenciamento de pull requests do repositório


- **Exemplo**:

Listar os pull requests com estado aberto

```sh
x tea repo pr ls --state open --repo <owner/repo>
```

Criar um pull request no repositório x-cmd/x-cmd com o título "The bug is fixed"

```sh
x tea repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x tea repo pr ls](#x-tea-repo-pr-ls) | Listar pull requests |
| [x tea repo pr create](#x-tea-repo-pr-create) | Criar pull request |
| [x tea repo pr edit](#x-tea-repo-pr-edit) | Editar pull request |
| [x tea repo pr info](#x-tea-repo-pr-info) | Mostrar informações do pull request |
| [x tea repo pr merge](#x-tea-repo-pr-merge) | Mesclar pull request |
| [x tea repo pr view](#x-tea-repo-pr-view) | Usar o navegador para abrir o pull request |


### x tea repo pr ls

Listar pull requests


- **Exemplo**:

Listar pull requests com estado aberto

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

- **Uso**:

```sh
x tea repo pr ls [OPTIONS] [FLAGS]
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


### x tea repo pr create

Criar pull request


- **Exemplo**:

Criou um pull request no repositório x-cmd/x-cmd com o título "The bug is fixed"

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Uso**:

```sh
x tea repo pr create [FLAGS]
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


### x tea repo pr edit

Editar pull request


- **Uso**:

```sh
x tea repo pr edit|ed [OPTIONS] [FLAGS] <#1>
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


### x tea repo pr info

Mostrar informações do pull request


- **Uso**:

```sh
x tea repo pr info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


### x tea repo pr merge

Mesclar pull request


- **Exemplo**:

Fazer squash merge do pull request &lt;pr_number&gt; em &lt;owner/repo&gt;

```sh
x fjo repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Uso**:

```sh
x tea repo pr merge [OPTIONS] [FLAGS] <#1>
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


### x tea repo pr view

Usar o navegador para abrir o pull request


- **Uso**:

```sh
x tea repo pr view <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


### x tea repo hook

Gerenciamento de webhooks do repositório


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x tea repo hook ls](#x-tea-repo-hook-ls) | Listar os webhooks do repositório |
| [x tea repo hook create](#x-tea-repo-hook-create) | Criar um webhook do repositório |
| [x tea repo hook edit](#x-tea-repo-hook-edit) | Editar a configuração do webhook do repositório |
| [x tea repo hook info](#x-tea-repo-hook-info) | Mostrar informações detalhadas do webhook do repositório |
| [x tea repo hook rm](#x-tea-repo-hook-rm) | Remover o webhook do repositório |


### x tea repo hook ls

Listar os webhooks do repositório


- **Uso**:

```sh
x tea repo hook ls
```

### x tea repo hook create

Criar um webhook do repositório


- **Uso**:

```sh
x tea repo hook create [OPTIONS] [FLAGS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--content_type` &lt;content_type&gt; |  | content_type da requisição |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_proprietário&gt;/&lt;caminho_do_repositório&gt; |
| `--url` &lt;url&gt; | A URL para a qual os payloads serão entregues |
| `--type` &lt;type&gt; | tipos de webhook |
| `--events` &lt;events(separator ,)&gt; | eventos que acionam o hook |
| `--branch_filter` &lt;string&gt; | filtro de branches |
| `--authorization_header` &lt;string&gt; | cabeçalho de autorização |
| `--active` | Determina se as notificações são enviadas quando o webhook é acionado |
| `--json`, `-j` | exibir os dados JSON brutos |


### x tea repo hook edit

Editar a configuração do webhook do repositório


- **Uso**:

```sh
x tea repo hook edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID dos webhooks |


- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--content_type` &lt;content_type&gt; |  | Content_type da requisição |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_do_proprietário&gt;/&lt;caminho_do_repositório&gt; |
| `--url` &lt;url&gt; | A URL para a qual os payloads serão entregues |
| `--events` &lt;events(separator ,)&gt; | eventos que acionam o hook |
| `--branch_filter` &lt;string&gt; | filtro de branch |
| `--authorization_header` &lt;string&gt; | cabeçalho de autorização |
| `--active` | Determina se as notificações são enviadas quando o webhook é acionado |
| `--json`, `-j` | exibir dados JSON brutos |


### x tea repo hook info

Mostrar informações detalhadas do webhook do repositório


- **Uso**:

```sh
x tea repo hook info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de webhooks |


### x tea repo hook rm

Remover o webhook do repositório


- **Uso**:

```sh
x tea repo hook rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de webhooks |


### x tea repo release

Gerenciamento de releases do repositório


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x tea repo release ls](#x-tea-repo-release-ls) | Listar versões do repositório |
| [x tea repo release create](#x-tea-repo-release-create) | Criar versão do repositório |
| [x tea repo release rm](#x-tea-repo-release-rm) | Remover versão do repositório |
| [x tea repo release edit](#x-tea-repo-release-edit) | Atualizar informações da versão |
| [x tea repo release info](#x-tea-repo-release-info) | Mostrar informações detalhadas do repositório |
| [x tea repo release latest](#x-tea-repo-release-latest) | Mostrar a versão mais recente |
| [x tea repo release attachment](#x-tea-repo-release-attachment) | Gerenciamento de anexos de versões do repositório |


### x tea repo release ls

Listar versões do repositório


- **Exemplo**:

Listar todas as versões lançadas do x-cmd

```sh
x tea repo release ls -r x-cmd/x-cmd
```

- **Uso**:

```sh
x tea repo release ls
```

### x tea repo release create

Criar versão do repositório


- **Uso**:

```sh
x tea repo release create [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;caminho_espaço&gt;/&lt;caminho_repositório&gt; |
| `--tag` &lt;tag_name&gt; | Indique o nome da etiqueta |
| `--name` &lt;release_name&gt; | Nome da versão |
| `--body` &lt;release_desc&gt; | Descrição da versão |
| `--target_commitish` &lt;target_commitish&gt; | Ramo da versão |
| `--draft` | Indica se é um rascunho |
| `--prerelease` | Indica se é uma versão preliminar |
| `--json`, `-j` | Emitir dados JSON brutos |


### x tea repo release rm

Remover versão do repositório


- **Uso**:

```sh
x tea repo release rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da versão |


### x tea repo release edit

Atualizar informações da versão


- **Uso**:

```sh
x tea repo release edit|ed <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da versão |


### x tea repo release info

Mostrar informações detalhadas do repositório


- **Uso**:

```sh
x tea repo release info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da release |


### x tea repo release latest

Mostrar a versão mais recente


- **Uso**:

```sh
x tea repo release latest
```

### x tea repo release attachment

Gerenciamento de anexos de versões do repositório


- **Exemplo**:

Listar os anexos da versão &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x tea repo release attachment ls --repo <owner/repo> --release_id <release_id>
```

Enviar o arquivo &lt;file_path&gt; como anexo da versão &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x tea repo release attachment upload --repo <owner/repo> --release_id <release_id> <file_path>
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x tea repo release attachment ls](#x-tea-repo-release-attachment-ls) | Listar anexos das versões do repositório |
| [x tea repo release attachment info](#x-tea-repo-release-attachment-info) | Obter informações de um anexo de versão do repositório |
| [x tea repo release attachment upload](#x-tea-repo-release-attachment-upload) | Enviar um anexo de versão do repositório |
| [x tea repo release attachment edit](#x-tea-repo-release-attachment-edit) | Editar informações dos anexos de versões do repositório |
| [x tea repo release attachment rm](#x-tea-repo-release-attachment-rm) | Excluir um anexo de versão do repositório |
| [x tea repo release attachment download](#x-tea-repo-release-attachment-download) | Baixar os recursos anexos especificados do repositório |
| [x tea repo release attachment downloadall](#x-tea-repo-release-attachment-downloadall) | Baixar todos os recursos anexos da versão especificada |


### x tea repo release attachment ls

Listar anexos das versões do repositório


- **Uso**:

```sh
x tea repo release attachment|asset ls
```

### x tea repo release attachment info

Obter informações de um anexo de versão do repositório


- **Uso**:

```sh
x tea repo release attachment|asset info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo |


### x tea repo release attachment upload

Enviar um anexo de versão do repositório


- **Uso**:

```sh
x tea repo release attachment|asset upload <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do arquivo anexo a ser enviado, stdin '-' |


### x tea repo release attachment edit

Editar informações dos anexos de versões do repositório


- **Uso**:

```sh
x tea repo release attachment|asset edit|ed <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo |


### x tea repo release attachment rm

Excluir um anexo de versão do repositório


- **Uso**:

```sh
x tea repo release attachment|asset rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo |


### x tea repo release attachment download

Baixar os recursos anexos especificados do repositório


- **Uso**:

```sh
x tea repo release attachment|asset download <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo |


### x tea repo release attachment downloadall

Baixar todos os recursos anexos da versão especificada


- **Uso**:

```sh
x tea repo release attachment|asset downloadall <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da release |
