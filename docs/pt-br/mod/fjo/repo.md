---
url: /pt-br/mod/fjo/repo.md
---
# x fjo repo

Gerenciamento de repositórios

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x fjo repo ls](#x-fjo-repo-ls) | Interface interativa para mostrar repositórios por proprietário |
| [x fjo repo ll](#x-fjo-repo-ll) | Interface interativa para mostrar repositórios por proprietário |
| [x fjo repo info](#x-fjo-repo-info) | Exibir informações do repositório |
| [x fjo repo cl](#x-fjo-repo-cl) | Clonar o repositório |
| [x fjo repo create](#x-fjo-repo-create) | Criar repositório |
| [x fjo repo edit](#x-fjo-repo-edit) | Editar a configuração do repositório |
| [x fjo repo tag](#x-fjo-repo-tag) | Listar as tags do repositório |
| [x fjo repo team](#x-fjo-repo-team) | Gerenciamento de equipes do repositório |
| [x fjo repo rm](#x-fjo-repo-rm) | Remover o repositório |
| [x fjo repo collaborator](#x-fjo-repo-collaborator) | Gerenciamento de colaboradores do repositório |
| [x fjo repo branch](#x-fjo-repo-branch) | Gerenciamento de branches do repositório |
| [x fjo repo pr](#x-fjo-repo-pr) | Gerenciamento de pull requests do repositório |
| [x fjo repo hook](#x-fjo-repo-hook) | Gerenciamento de webhooks do repositório |
| [x fjo repo release](#x-fjo-repo-release) | Gerenciamento de releases do repositório |


### x fjo repo ls

Interface interativa para mostrar repositórios por proprietário



`x fjo repo ls` é um comando combinado de múltiplos comandos para uso conveniente de
* `x fjo user repo ls`
* `x fjo org repo ls`



Se você precisar de mais opções de controle, por favor use-as


- **Exemplo**:

Exibir como lista os repositórios do usuário atual

```sh
x fjo repo ls
```

Listar os repositórios da organização usando uma interface interativa

```sh
x fjo repo ls <org_path>
```

- **Uso**:

```sh
x fjo repo ls
```

### x fjo repo ll

Interface interativa para mostrar repositórios por proprietário


- **Uso**:

```sh
x fjo repo ll
```

### x fjo repo info

Exibir informações do repositório


- **Uso**:

```sh
x fjo repo info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositório&gt; |


### x fjo repo cl

Clonar o repositório


- **Uso**:

```sh
x fjo repo cl|clone <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;owner&gt;/&lt;repo&gt; |


### x fjo repo create

Criar repositório



`x fjo repo create` é um comando combinado de múltiplos comandos para uso conveniente de
* `x fjo user repo create`
* `x fjo org repo create`

Se você precisar de mais opções de controle ou usá-lo em scripts, por favor use-as


- **Exemplo**:

Criar um repositório público chamado x-cmd

```sh
x fjo repo create --access public x-cmd
```

- **Uso**:

```sh
x fjo repo create <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x fjo repo edit

Editar a configuração do repositório


- **Exemplo**:

Mudar o repositório x-cmd para um repositório privado

```sh
x fjo repo edit --access private user/x-cmd
```

Renomear o repositório "x-cmd" para "myrepo"

```sh
x fjo repo edit --name myrepo user/x-cmd
```

- **Uso**:

```sh
x fjo repo edit|ed <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;caminho_do_proprietário&gt;/&lt;caminho_do_repositório&gt; |


### x fjo repo tag

Listar as tags do repositório


- **Uso**:

```sh
x fjo repo tag
```

### x fjo repo team

Gerenciamento de equipes do repositório


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x fjo repo team ls](#x-fjo-repo-team-ls) | Listar as equipes do repositório |
| [x fjo repo team add](#x-fjo-repo-team-add) | Adicionar uma equipe a um repositório |
| [x fjo repo team rm](#x-fjo-repo-team-rm) | Remover uma equipe de um repositório |


### x fjo repo team ls

Listar as equipes do repositório


- **Uso**:

```sh
x fjo repo team ls
```

### x fjo repo team add

Adicionar uma equipe a um repositório


- **Exemplo**:

Adicionar uma equipe ao repositório &lt;repo&gt;

```sh
x fjo repo team add --repo <owner/repo> --team <team_name>
```

- **Uso**:

```sh
x fjo repo team add
```

### x fjo repo team rm

Remover uma equipe de um repositório


- **Exemplo**:

Adicionar o repositório existente &lt;repo&gt; à equipe

```sh
x fjo repo team rm --repo <owner/repo> --team <team_name>
```

- **Uso**:

```sh
x fjo repo team rm
```

### x fjo repo rm

Remover o repositório


- **Uso**:

```sh
x fjo repo rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositório&gt; |


### x fjo repo collaborator

Gerenciamento de colaboradores do repositório


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x fjo repo collaborator ls](#x-fjo-repo-collaborator-ls) | Interface interativa para mostrar colaboradores do repositório |
| [x fjo repo collaborator ll](#x-fjo-repo-collaborator-ll) | A tabela de terminal mostra colaboradores do repositório |
| [x fjo repo collaborator add](#x-fjo-repo-collaborator-add) | Adicionar colaborador ao repositório |
| [x fjo repo collaborator edit](#x-fjo-repo-collaborator-edit) | Editar o papel do colaborador do repositório |
| [x fjo repo collaborator rm](#x-fjo-repo-collaborator-rm) | Remover colaborador do repositório |


### x fjo repo collaborator ls

Interface interativa para mostrar colaboradores do repositório


- **Exemplo**:

Listar os colaboradores do repositório &lt;owner&gt;/&lt;repo&gt; com interface interativa

```sh
x fjo repo collaborator ls --repo <owner>/<repo>
```

- **Uso**:

```sh
x fjo repo collaborator|c ls [FLAGS]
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


### x fjo repo collaborator ll

A tabela de terminal mostra colaboradores do repositório


- **Exemplo**:

Listar os colaboradores do repositório &lt;owner&gt;/&lt;repo&gt; com tabela de terminal

```sh
x fjo repo collaborator ll --repo <owner>/<repo>
```

- **Uso**:

```sh
x fjo repo collaborator|c ll [FLAGS]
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


### x fjo repo collaborator add

Adicionar colaborador ao repositório


- **Exemplo**:

Adicionar o colaborador &lt;user&gt; a &lt;org&gt;/&lt;repo&gt;. E a permissão é push

```sh
x fjo repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Uso**:

```sh
x fjo repo collaborator|c add <#1> <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho de login do usuário |
| `#n` |  |


### x fjo repo collaborator edit

Editar o papel do colaborador do repositório


- **Uso**:

```sh
x fjo repo collaborator|c edit|ed <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho de login do usuário |


### x fjo repo collaborator rm

Remover colaborador do repositório


- **Uso**:

```sh
x fjo repo collaborator|c rm <#1> <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho de login do usuário |
| `#n` |  |


### x fjo repo branch

Gerenciamento de branches do repositório


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x fjo repo branch ls](#x-fjo-repo-branch-ls) | Interface interativa para mostrar branches do repositório |
| [x fjo repo branch ll](#x-fjo-repo-branch-ll) | A tabela de terminal mostra branches do repositório |
| [x fjo repo branch info](#x-fjo-repo-branch-info) | Exibir as informações detalhadas do branch |
| [x fjo repo branch create](#x-fjo-repo-branch-create) | Criar branch do repositório |
| [x fjo repo branch default](#x-fjo-repo-branch-default) | Definir o branch padrão do repositório |


### x fjo repo branch ls

Interface interativa para mostrar branches do repositório


- **Exemplo**:

Usando uma interface interativa, listar todos os branches do repositório x-cmd/x-cmd

```sh
x fjo repo branch ls -r x-cmd/x-cmd
```

- **Uso**:

```sh
x fjo repo branch ls
```

### x fjo repo branch ll

A tabela de terminal mostra branches do repositório


- **Exemplo**:

Usando uma tabela de terminal, listar todos os branches do repositório x-cmd/x-cmd

```sh
x fjo repo branch ll -r x-cmd/x-cmd
```

- **Uso**:

```sh
x fjo repo branch ll
```

### x fjo repo branch info

Exibir as informações detalhadas do branch


- **Exemplo**:

Listar os detalhes do branch main no repositório x-cmd/x-cmd

```sh
x fjo repo branch info --repo x-cmd/x-cmd main
```

- **Uso**:

```sh
x fjo repo branch info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do branch |


### x fjo repo branch create

Criar branch do repositório


- **Uso**:

```sh
x fjo repo branch create
```

### x fjo repo branch default

Definir o branch padrão do repositório


- **Uso**:

```sh
x fjo repo branch default <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do branch |


### x fjo repo pr

Gerenciamento de pull requests do repositório


- **Exemplo**:

Listar pull requests com estado aberto

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

Criado um pull request no repositório x-cmd/x-cmd com o título "The bug is fixed"

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x fjo repo pr ls](#x-fjo-repo-pr-ls) | Listar pull requests |
| [x fjo repo pr create](#x-fjo-repo-pr-create) | Criar pull request |
| [x fjo repo pr edit](#x-fjo-repo-pr-edit) | Editar pull request |
| [x fjo repo pr info](#x-fjo-repo-pr-info) | Mostrar informações do pull request |
| [x fjo repo pr merge](#x-fjo-repo-pr-merge) | Mesclar pull request |
| [x fjo repo pr view](#x-fjo-repo-pr-view) | Usar o navegador para abrir o pull request |


### x fjo repo pr ls

Listar pull requests


- **Exemplo**:

Listar pull requests com estado aberto

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

- **Uso**:

```sh
x fjo repo pr ls [OPTIONS] [FLAGS]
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


### x fjo repo pr create

Criar pull request


- **Exemplo**:

Criou um pull request no repositório x-cmd/x-cmd com o título "The bug is fixed"

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Uso**:

```sh
x fjo repo pr create [FLAGS]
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


### x fjo repo pr edit

Editar pull request


- **Uso**:

```sh
x fjo repo pr edit|ed [OPTIONS] [FLAGS] <#1>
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


### x fjo repo pr info

Mostrar informações do pull request


- **Uso**:

```sh
x fjo repo pr info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


### x fjo repo pr merge

Mesclar pull request


- **Exemplo**:

Fazer squash merge do pull request &lt;pr_number&gt; em &lt;owner/repo&gt;

```sh
x fjo repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Uso**:

```sh
x fjo repo pr merge [OPTIONS] [FLAGS] <#1>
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


### x fjo repo pr view

Usar o navegador para abrir o pull request


- **Uso**:

```sh
x fjo repo pr view <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


### x fjo repo hook

Gerenciamento de webhooks do repositório


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x fjo repo hook ls](#x-fjo-repo-hook-ls) | Listar os webhooks do repositório |
| [x fjo repo hook create](#x-fjo-repo-hook-create) | Criar um webhook para o repositório |
| [x fjo repo hook edit](#x-fjo-repo-hook-edit) | Editar a configuração do webhook do repositório |
| [x fjo repo hook info](#x-fjo-repo-hook-info) | Mostrar informações detalhadas do webhook do repositório |
| [x fjo repo hook rm](#x-fjo-repo-hook-rm) | Remover o webhook do repositório |


### x fjo repo hook ls

Listar os webhooks do repositório


- **Uso**:

```sh
x fjo repo hook ls
```

### x fjo repo hook create

Criar um webhook para o repositório


- **Uso**:

```sh
x fjo repo hook create [OPTIONS] [FLAGS]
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


### x fjo repo hook edit

Editar a configuração do webhook do repositório


- **Uso**:

```sh
x fjo repo hook edit|ed [OPTIONS] [FLAGS] <#1>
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


### x fjo repo hook info

Mostrar informações detalhadas do webhook do repositório


- **Uso**:

```sh
x fjo repo hook info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de webhooks |


### x fjo repo hook rm

Remover o webhook do repositório


- **Uso**:

```sh
x fjo repo hook rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de webhooks |


### x fjo repo release

Gerenciamento de releases do repositório


- **Exemplo**:

Listar todas as versões publicadas do x-cmd

```sh
x fjo repo release ls -r x-cmd/x-cmd
```

Criar uma release para a tag v0.0.1 no repositório x-cmd/x-cmd

```sh
x fjo repo release create --repo x-cmd/x-cmd --tag v0.0.1
```

Carregar o arquivo &lt;file_path&gt; como anexo da release &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x fjo repo release attachment upload --repo <owner/repo> --release_id <release_id> <file_path>
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x fjo repo release ls](#x-fjo-repo-release-ls) | Listar as versões lançadas do repositório |
| [x fjo repo release create](#x-fjo-repo-release-create) | Criar uma versão lançada do repositório |
| [x fjo repo release rm](#x-fjo-repo-release-rm) | Remover uma versão lançada do repositório |
| [x fjo repo release edit](#x-fjo-repo-release-edit) | Atualizar as informações da versão lançada |
| [x fjo repo release info](#x-fjo-repo-release-info) | Mostrar as informações detalhadas do repositório |
| [x fjo repo release latest](#x-fjo-repo-release-latest) | Mostrar a versão lançada mais recente |
| [x fjo repo release attachment](#x-fjo-repo-release-attachment) | Gerenciamento dos anexos das versões lançadas do repositório |


### x fjo repo release ls

Listar as versões lançadas do repositório


- **Exemplo**:

Listar todas as versões lançadas do x-cmd

```sh
x fjo repo release ls -r x-cmd/x-cmd
```

- **Uso**:

```sh
x fjo repo release ls
```

### x fjo repo release create

Criar uma versão lançada do repositório


- **Exemplo**:

Criar uma versão lançada para a tag v0.0.1

```sh
x fjo repo release create -r x-cmd/x-cmd --tag v0.0.1
```

Criar no branch main do x-cmd/x-cmd uma versão lançada com nome v1.1.0 e descrição '# v1.1.0'

```sh
x fjo repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **Uso**:

```sh
x fjo repo release create [FLAGS]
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


### x fjo repo release rm

Remover uma versão lançada do repositório


- **Exemplo**:

Remover a versão lançada com ID &lt;release_id&gt; no repositório x-cmd/x-cmd

```sh
x fjo repo release rm -r x-cmd/x-cmd <release_id>
```

- **Uso**:

```sh
x fjo repo release rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da versão |


### x fjo repo release edit

Atualizar as informações da versão lançada


- **Exemplo**:

Editar a versão lançada com ID &lt;release_id&gt; como versão preliminar

```sh
x fjo repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **Uso**:

```sh
x fjo repo release edit|ed <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da versão |


### x fjo repo release info

Mostrar as informações detalhadas do repositório


- **Exemplo**:

Mostrar as informações da versão lançada com ID &lt;release_id&gt; no repositório x-cmd/x-cmd

```sh
x fjo repo release info -r x-cmd/x-cmd <release_id>
```

- **Uso**:

```sh
x fjo repo release info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da release |


### x fjo repo release latest

Mostrar a versão lançada mais recente


- **Exemplo**:

Mostrar a versão lançada mais recente do x-cmd/x-cmd

```sh
x fjo repo release latest -r x-cmd/x-cmd
```

- **Uso**:

```sh
x fjo repo release latest
```

### x fjo repo release attachment

Gerenciamento dos anexos das versões lançadas do repositório


- **Exemplo**:

Listar todos os anexos da versão lançada com ID &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x fjo repo release attachment ls --repo <owner/repo> --release_id <release_id>
```

Enviar o arquivo &lt;file_path&gt; como anexos da versão lançada &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x fjo repo release attachment upload --repo <owner/repo> --release_id <release_id> <file_path>
```

Baixar todos os anexos da versão lançada com ID &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x fjo repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x fjo repo release attachment ls](#x-fjo-repo-release-attachment-ls) | Listar os anexos das versões lançadas do repositório |
| [x fjo repo release attachment info](#x-fjo-repo-release-attachment-info) | Obter as informações de um anexo de uma versão lançada do repositório |
| [x fjo repo release attachment upload](#x-fjo-repo-release-attachment-upload) | Enviar um anexo de uma versão lançada do repositório |
| [x fjo repo release attachment edit](#x-fjo-repo-release-attachment-edit) | Editar as informações do anexo de uma versão lançada do repositório |
| [x fjo repo release attachment rm](#x-fjo-repo-release-attachment-rm) | Excluir um anexo de uma versão lançada do repositório |
| [x fjo repo release attachment download](#x-fjo-repo-release-attachment-download) | Baixar os anexos especificados do repositório |
| [x fjo repo release attachment downloadall](#x-fjo-repo-release-attachment-downloadall) | Baixar todos os anexos da versão lançada especificada |


### x fjo repo release attachment ls

Listar os anexos das versões lançadas do repositório


- **Exemplo**:

Listar todos os anexos da versão lançada com ID &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x fjo repo release attachment ls --repo <owner/repo> --release_id <release_id>
```

- **Uso**:

```sh
x fjo repo release attachment|asset ls
```

### x fjo repo release attachment info

Obter as informações de um anexo de uma versão lançada do repositório


- **Exemplo**:

Mostrar as informações do anexo com ID &lt;attachment_id&gt; no repositório &lt;owner/repo&gt;

```sh
x fjo repo release attachment info --repo <owner/repo> --release_id <release_id> <attachment_id>
```

- **Uso**:

```sh
x fjo repo release attachment|asset info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo |


### x fjo repo release attachment upload

Enviar um anexo de uma versão lançada do repositório


- **Exemplo**:

Enviar o arquivo &lt;file_path&gt; como anexos da versão lançada &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x fjo repo release attachment upload --repo <owner/repo> --release_id <release_id> <file_path>
```

- **Uso**:

```sh
x fjo repo release attachment|asset upload <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do arquivo anexo a ser enviado, stdin '-' |


### x fjo repo release attachment edit

Editar as informações do anexo de uma versão lançada do repositório


- **Exemplo**:

Renomear os anexos no repositório &lt;owner/repo&gt;

```sh
x fjo repo release attachment edit --repo <owner/repo> --release_id <release_id> --name <file_name> <attachment_id>
```

- **Uso**:

```sh
x fjo repo release attachment|asset edit|ed <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo |


### x fjo repo release attachment rm

Excluir um anexo de uma versão lançada do repositório


- **Exemplo**:

Remover o anexo com ID &lt;attachment_id&gt; no repositório &lt;owner/repo&gt;

```sh
x fjo repo release attachment rm --repo <owner/repo> --release_id <release_id> <attachment_id>
```

- **Uso**:

```sh
x fjo repo release attachment|asset rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo |


### x fjo repo release attachment download

Baixar os anexos especificados do repositório


- **Exemplo**:

Baixar o anexo com ID &lt;attachment_id&gt; no repositório &lt;owner/repo&gt;

```sh
x fjo repo release attachment download --repo <owner/repo> --release_id <release_id> <attachment_id>
```

- **Uso**:

```sh
x fjo repo release attachment|asset download <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo |


### x fjo repo release attachment downloadall

Baixar todos os anexos da versão lançada especificada


- **Exemplo**:

Baixar todos os anexos da versão lançada com ID &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x fjo repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Uso**:

```sh
x fjo repo release attachment|asset downloadall <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da release |
