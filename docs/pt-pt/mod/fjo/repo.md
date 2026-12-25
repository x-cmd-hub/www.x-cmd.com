---
url: /pt-pt/mod/fjo/repo.md
---
# x fjo repo

Gestão de repositórios

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x fjo repo ls](#x-fjo-repo-ls) | Interface interativa para mostrar repositórios por proprietário |
| [x fjo repo ll](#x-fjo-repo-ll) | Interface interativa para mostrar repositórios por proprietário |
| [x fjo repo info](#x-fjo-repo-info) | Apresentar informações do repositório |
| [x fjo repo cl](#x-fjo-repo-cl) | Clonar o repositório |
| [x fjo repo create](#x-fjo-repo-create) | Criar repositório |
| [x fjo repo edit](#x-fjo-repo-edit) | Editar a configuração do repositório |
| [x fjo repo tag](#x-fjo-repo-tag) | Listar as tags do repositório |
| [x fjo repo team](#x-fjo-repo-team) | Gestão de equipas do repositório |
| [x fjo repo rm](#x-fjo-repo-rm) | Remover o repositório |
| [x fjo repo collaborator](#x-fjo-repo-collaborator) | Gestão de colaboradores do repositório |
| [x fjo repo branch](#x-fjo-repo-branch) | Gestão de branches do repositório |
| [x fjo repo pr](#x-fjo-repo-pr) | Gestão de pull requests do repositório |
| [x fjo repo hook](#x-fjo-repo-hook) | Gestão de webhooks do repositório |
| [x fjo repo release](#x-fjo-repo-release) | Gestão de releases do repositório |


### x fjo repo ls

Interface interativa para mostrar repositórios por proprietário



`x fjo repo ls` é um comando combinado de múltiplos comandos para uso conveniente de
* `x fjo user repo ls`
* `x fjo org repo ls`



Se precisares de mais opções de controlo, usa-os


- **Exemplos**:

Mostrar em lista os repositórios do utilizador atual

```sh
x fjo repo ls
```

Listar os repositórios da organização através de uma interface interativa

```sh
x fjo repo ls <org_path>
```

- **Utilização**:

```sh
x fjo repo ls
```

### x fjo repo ll

Interface interativa para mostrar repositórios por proprietário


- **Utilização**:

```sh
x fjo repo ll
```

### x fjo repo info

Apresentar informações do repositório


- **Utilização**:

```sh
x fjo repo info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositório&gt; |


### x fjo repo cl

Clonar o repositório


- **Utilização**:

```sh
x fjo repo cl|clone <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;owner&gt;/&lt;repo&gt; |


### x fjo repo create

Criar repositório



`x fjo repo create` é um comando combinado de múltiplos comandos para uso conveniente de
* `x fjo user repo create`
* `x fjo org repo create`

Se precisares de mais opções de controlo ou de o usar em scripts, usa-os


- **Exemplos**:

Criar um repositório público chamado x-cmd

```sh
x fjo repo create --access public x-cmd
```

- **Utilização**:

```sh
x fjo repo create <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x fjo repo edit

Editar a configuração do repositório


- **Exemplos**:

Mudar o repositório x-cmd para um repositório privado

```sh
x fjo repo edit --access private user/x-cmd
```

Mudar o nome do repositório "x-cmd" para "myrepo"

```sh
x fjo repo edit --name myrepo user/x-cmd
```

- **Utilização**:

```sh
x fjo repo edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;caminho_do_proprietário&gt;/&lt;caminho_do_repositório&gt; |


### x fjo repo tag

Listar as tags do repositório


- **Utilização**:

```sh
x fjo repo tag
```

### x fjo repo team

Gestão de equipas do repositório


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x fjo repo team ls](#x-fjo-repo-team-ls) | Listar as equipas do repositório |
| [x fjo repo team add](#x-fjo-repo-team-add) | Adicionar uma equipa a um repositório |
| [x fjo repo team rm](#x-fjo-repo-team-rm) | Remover uma equipa de um repositório |


### x fjo repo team ls

Listar as equipas do repositório


- **Utilização**:

```sh
x fjo repo team ls
```

### x fjo repo team add

Adicionar uma equipa a um repositório


- **Exemplos**:

Adicionar uma equipa ao repositório &lt;repo&gt;

```sh
x fjo repo team add --repo <owner/repo> --team <team_name>
```

- **Utilização**:

```sh
x fjo repo team add
```

### x fjo repo team rm

Remover uma equipa de um repositório


- **Exemplos**:

Adicionar o repositório existente &lt;repo&gt; à equipa

```sh
x fjo repo team rm --repo <owner/repo> --team <team_name>
```

- **Utilização**:

```sh
x fjo repo team rm
```

### x fjo repo rm

Remover o repositório


- **Utilização**:

```sh
x fjo repo rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositório&gt; |


### x fjo repo collaborator

Gestão de colaboradores do repositório


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x fjo repo collaborator ls](#x-fjo-repo-collaborator-ls) | Interface interativa para mostrar colaboradores do repositório |
| [x fjo repo collaborator ll](#x-fjo-repo-collaborator-ll) | A tabela de terminal mostra colaboradores do repositório |
| [x fjo repo collaborator add](#x-fjo-repo-collaborator-add) | Adicionar colaborador ao repositório |
| [x fjo repo collaborator edit](#x-fjo-repo-collaborator-edit) | Editar o papel do colaborador do repositório |
| [x fjo repo collaborator rm](#x-fjo-repo-collaborator-rm) | Remover colaborador do repositório |


### x fjo repo collaborator ls

Interface interativa para mostrar colaboradores do repositório


- **Exemplos**:

Listar os colaboradores do repositório &lt;owner&gt;/&lt;repo&gt; com interface interativa

```sh
x fjo repo collaborator ls --repo <owner>/<repo>
```

- **Utilização**:

```sh
x fjo repo collaborator|c ls [FLAGS]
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


### x fjo repo collaborator ll

A tabela de terminal mostra colaboradores do repositório


- **Exemplos**:

Listar os colaboradores do repositório &lt;owner&gt;/&lt;repo&gt; com tabela de terminal

```sh
x fjo repo collaborator ll --repo <owner>/<repo>
```

- **Utilização**:

```sh
x fjo repo collaborator|c ll [FLAGS]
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


### x fjo repo collaborator add

Adicionar colaborador ao repositório


- **Exemplos**:

Adicionar o colaborador &lt;user&gt; a &lt;org&gt;/&lt;repo&gt;. E a permissão é push

```sh
x fjo repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Utilização**:

```sh
x fjo repo collaborator|c add <#1> <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho de login do utilizador |
| `#n` |  |


### x fjo repo collaborator edit

Editar o papel do colaborador do repositório


- **Utilização**:

```sh
x fjo repo collaborator|c edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho de login do utilizador |


### x fjo repo collaborator rm

Remover colaborador do repositório


- **Utilização**:

```sh
x fjo repo collaborator|c rm <#1> <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho de login do utilizador |
| `#n` |  |


### x fjo repo branch

Gestão de branches do repositório


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x fjo repo branch ls](#x-fjo-repo-branch-ls) | Interface interativa para mostrar branches do repositório |
| [x fjo repo branch ll](#x-fjo-repo-branch-ll) | A tabela de terminal mostra branches do repositório |
| [x fjo repo branch info](#x-fjo-repo-branch-info) | Apresentar as informações detalhadas do branch |
| [x fjo repo branch create](#x-fjo-repo-branch-create) | Criar branch do repositório |
| [x fjo repo branch default](#x-fjo-repo-branch-default) | Definir o branch predefinido do repositório |


### x fjo repo branch ls

Interface interativa para mostrar branches do repositório


- **Exemplos**:

Com uma interface interativa, listar todos os branches do repositório x-cmd/x-cmd

```sh
x fjo repo branch ls -r x-cmd/x-cmd
```

- **Utilização**:

```sh
x fjo repo branch ls
```

### x fjo repo branch ll

A tabela de terminal mostra branches do repositório


- **Exemplos**:

Com uma tabela de terminal, listar todos os branches do repositório x-cmd/x-cmd

```sh
x fjo repo branch ll -r x-cmd/x-cmd
```

- **Utilização**:

```sh
x fjo repo branch ll
```

### x fjo repo branch info

Apresentar as informações detalhadas do branch


- **Exemplos**:

Listar os detalhes do branch main no repositório x-cmd/x-cmd

```sh
x fjo repo branch info --repo x-cmd/x-cmd main
```

- **Utilização**:

```sh
x fjo repo branch info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do branch |


### x fjo repo branch create

Criar branch do repositório


- **Utilização**:

```sh
x fjo repo branch create
```

### x fjo repo branch default

Definir o branch predefinido do repositório


- **Utilização**:

```sh
x fjo repo branch default <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do branch |


### x fjo repo pr

Gestão de pull requests do repositório


- **Exemplos**:

Listar pull requests com estado aberto

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

Criar um pull request no repositório x-cmd/x-cmd com o título "The bug is fixed"

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x fjo repo pr ls](#x-fjo-repo-pr-ls) | Listar pull requests |
| [x fjo repo pr create](#x-fjo-repo-pr-create) | Criar pull request |
| [x fjo repo pr edit](#x-fjo-repo-pr-edit) | Editar pull request |
| [x fjo repo pr info](#x-fjo-repo-pr-info) | Mostrar informações do pull request |
| [x fjo repo pr merge](#x-fjo-repo-pr-merge) | Fazer merge de pull request |
| [x fjo repo pr view](#x-fjo-repo-pr-view) | Usar o navegador para abrir o pull request |


### x fjo repo pr ls

Listar pull requests


- **Exemplos**:

Listar pull requests com estado aberto

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

- **Utilização**:

```sh
x fjo repo pr ls [OPTIONS] [FLAGS]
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


### x fjo repo pr create

Criar pull request


- **Exemplos**:

Criou um pull request no repositório x-cmd/x-cmd com o título "The bug is fixed"

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Utilização**:

```sh
x fjo repo pr create [FLAGS]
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


### x fjo repo pr edit

Editar pull request


- **Utilização**:

```sh
x fjo repo pr edit|ed [OPTIONS] [FLAGS] <#1>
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


### x fjo repo pr info

Mostrar informações do pull request


- **Utilização**:

```sh
x fjo repo pr info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


### x fjo repo pr merge

Fazer merge de pull request


- **Exemplos**:

Fazer squash merge do pull request &lt;pr_number&gt; em &lt;owner/repo&gt;

```sh
x fjo repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Utilização**:

```sh
x fjo repo pr merge [OPTIONS] [FLAGS] <#1>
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


### x fjo repo pr view

Usar o navegador para abrir o pull request


- **Utilização**:

```sh
x fjo repo pr view <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


### x fjo repo hook

Gestão de webhooks do repositório


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x fjo repo hook ls](#x-fjo-repo-hook-ls) | Listar os webhooks do repositório |
| [x fjo repo hook create](#x-fjo-repo-hook-create) | Criar um webhook para o repositório |
| [x fjo repo hook edit](#x-fjo-repo-hook-edit) | Editar a configuração do webhook do repositório |
| [x fjo repo hook info](#x-fjo-repo-hook-info) | Mostrar informações detalhadas do webhook do repositório |
| [x fjo repo hook rm](#x-fjo-repo-hook-rm) | Remover o webhook do repositório |


### x fjo repo hook ls

Listar os webhooks do repositório


- **Utilização**:

```sh
x fjo repo hook ls
```

### x fjo repo hook create

Criar um webhook para o repositório


- **Utilização**:

```sh
x fjo repo hook create [OPTIONS] [FLAGS]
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


### x fjo repo hook edit

Editar a configuração do webhook do repositório


- **Utilização**:

```sh
x fjo repo hook edit|ed [OPTIONS] [FLAGS] <#1>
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


### x fjo repo hook info

Mostrar informações detalhadas do webhook do repositório


- **Utilização**:

```sh
x fjo repo hook info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de webhooks |


### x fjo repo hook rm

Remover o webhook do repositório


- **Utilização**:

```sh
x fjo repo hook rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de webhooks |


### x fjo repo release

Gestão de releases do repositório


- **Exemplos**:

Listar todas as versões publicadas do x-cmd

```sh
x fjo repo release ls -r x-cmd/x-cmd
```

Criar uma release para a tag v0.0.1 no repositório x-cmd/x-cmd

```sh
x fjo repo release create --repo x-cmd/x-cmd --tag v0.0.1
```

Carregar o ficheiro &lt;file_path&gt; como anexo da release &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x fjo repo release attachment upload --repo <owner/repo> --release_id <release_id> <file_path>
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x fjo repo release ls](#x-fjo-repo-release-ls) | Listar as versões lançadas do repositório |
| [x fjo repo release create](#x-fjo-repo-release-create) | Criar uma versão lançada do repositório |
| [x fjo repo release rm](#x-fjo-repo-release-rm) | Remover uma versão lançada do repositório |
| [x fjo repo release edit](#x-fjo-repo-release-edit) | Atualizar as informações da versão lançada |
| [x fjo repo release info](#x-fjo-repo-release-info) | Mostrar as informações detalhadas do repositório |
| [x fjo repo release latest](#x-fjo-repo-release-latest) | Mostrar a versão lançada mais recente |
| [x fjo repo release attachment](#x-fjo-repo-release-attachment) | Gestão dos anexos das versões lançadas do repositório |


### x fjo repo release ls

Listar as versões lançadas do repositório


- **Exemplos**:

Listar todas as versões lançadas do x-cmd

```sh
x fjo repo release ls -r x-cmd/x-cmd
```

- **Utilização**:

```sh
x fjo repo release ls
```

### x fjo repo release create

Criar uma versão lançada do repositório


- **Exemplos**:

Criar uma versão lançada para a tag v0.0.1

```sh
x fjo repo release create -r x-cmd/x-cmd --tag v0.0.1
```

Criar no branch main do x-cmd/x-cmd uma versão lançada com nome v1.1.0 e descrição '# v1.1.0'

```sh
x fjo repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **Utilização**:

```sh
x fjo repo release create [FLAGS]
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


### x fjo repo release rm

Remover uma versão lançada do repositório


- **Exemplos**:

Remover a versão lançada com ID &lt;release_id&gt; no repositório x-cmd/x-cmd

```sh
x fjo repo release rm -r x-cmd/x-cmd <release_id>
```

- **Utilização**:

```sh
x fjo repo release rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da versão |


### x fjo repo release edit

Atualizar as informações da versão lançada


- **Exemplos**:

Editar a versão lançada com ID &lt;release_id&gt; como versão preliminar

```sh
x fjo repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **Utilização**:

```sh
x fjo repo release edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da versão |


### x fjo repo release info

Mostrar as informações detalhadas do repositório


- **Exemplos**:

Mostrar as informações da versão lançada com ID &lt;release_id&gt; no repositório x-cmd/x-cmd

```sh
x fjo repo release info -r x-cmd/x-cmd <release_id>
```

- **Utilização**:

```sh
x fjo repo release info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da release |


### x fjo repo release latest

Mostrar a versão lançada mais recente


- **Exemplos**:

Mostrar a versão lançada mais recente do x-cmd/x-cmd

```sh
x fjo repo release latest -r x-cmd/x-cmd
```

- **Utilização**:

```sh
x fjo repo release latest
```

### x fjo repo release attachment

Gestão dos anexos das versões lançadas do repositório


- **Exemplos**:

Listar todos os anexos da versão lançada com ID &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x fjo repo release attachment ls --repo <owner/repo> --release_id <release_id>
```

Enviar o ficheiro &lt;file_path&gt; como anexos da versão lançada &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x fjo repo release attachment upload --repo <owner/repo> --release_id <release_id> <file_path>
```

Descarregar todos os anexos da versão lançada com ID &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x fjo repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x fjo repo release attachment ls](#x-fjo-repo-release-attachment-ls) | Listar os anexos das versões lançadas do repositório |
| [x fjo repo release attachment info](#x-fjo-repo-release-attachment-info) | Obter as informações de um anexo de uma versão lançada do repositório |
| [x fjo repo release attachment upload](#x-fjo-repo-release-attachment-upload) | Enviar um anexo de uma versão lançada do repositório |
| [x fjo repo release attachment edit](#x-fjo-repo-release-attachment-edit) | Editar as informações do anexo de uma versão lançada do repositório |
| [x fjo repo release attachment rm](#x-fjo-repo-release-attachment-rm) | Eliminar um anexo de uma versão lançada do repositório |
| [x fjo repo release attachment download](#x-fjo-repo-release-attachment-download) | Descarregar os anexos especificados do repositório |
| [x fjo repo release attachment downloadall](#x-fjo-repo-release-attachment-downloadall) | Descarregar todos os anexos da versão lançada especificada |


### x fjo repo release attachment ls

Listar os anexos das versões lançadas do repositório


- **Exemplos**:

Listar todos os anexos da versão lançada com ID &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x fjo repo release attachment ls --repo <owner/repo> --release_id <release_id>
```

- **Utilização**:

```sh
x fjo repo release attachment|asset ls
```

### x fjo repo release attachment info

Obter as informações de um anexo de uma versão lançada do repositório


- **Exemplos**:

Mostrar as informações do anexo com ID &lt;attachment_id&gt; no repositório &lt;owner/repo&gt;

```sh
x fjo repo release attachment info --repo <owner/repo> --release_id <release_id> <attachment_id>
```

- **Utilização**:

```sh
x fjo repo release attachment|asset info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo |


### x fjo repo release attachment upload

Enviar um anexo de uma versão lançada do repositório


- **Exemplos**:

Enviar o ficheiro &lt;file_path&gt; como anexos da versão lançada &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x fjo repo release attachment upload --repo <owner/repo> --release_id <release_id> <file_path>
```

- **Utilização**:

```sh
x fjo repo release attachment|asset upload <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do ficheiro anexo a ser enviado, stdin '-' |


### x fjo repo release attachment edit

Editar as informações do anexo de uma versão lançada do repositório


- **Exemplos**:

Mudar o nome dos anexos no repositório &lt;owner/repo&gt;

```sh
x fjo repo release attachment edit --repo <owner/repo> --release_id <release_id> --name <file_name> <attachment_id>
```

- **Utilização**:

```sh
x fjo repo release attachment|asset edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo |


### x fjo repo release attachment rm

Eliminar um anexo de uma versão lançada do repositório


- **Exemplos**:

Remover o anexo com ID &lt;attachment_id&gt; no repositório &lt;owner/repo&gt;

```sh
x fjo repo release attachment rm --repo <owner/repo> --release_id <release_id> <attachment_id>
```

- **Utilização**:

```sh
x fjo repo release attachment|asset rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo |


### x fjo repo release attachment download

Descarregar os anexos especificados do repositório


- **Exemplos**:

Descarregar o anexo com ID &lt;attachment_id&gt; no repositório &lt;owner/repo&gt;

```sh
x fjo repo release attachment download --repo <owner/repo> --release_id <release_id> <attachment_id>
```

- **Utilização**:

```sh
x fjo repo release attachment|asset download <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo |


### x fjo repo release attachment downloadall

Descarregar todos os anexos da versão lançada especificada


- **Exemplos**:

Descarregar todos os anexos da versão lançada com ID &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x fjo repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Utilização**:

```sh
x fjo repo release attachment|asset downloadall <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da release |
