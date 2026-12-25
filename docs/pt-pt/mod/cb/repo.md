---
url: /pt-pt/mod/cb/repo.md
---
# x cb repo

Gestão de repositórios

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x cb repo ls](#x-cb-repo-ls) | Interface interativa para mostrar os repositórios do proprietário |
| [x cb repo ll](#x-cb-repo-ll) | Tabela de terminal para mostrar os repositórios do proprietário |
| [x cb repo info](#x-cb-repo-info) | Mostrar informações do repositório |
| [x cb repo cl](#x-cb-repo-cl) | Clonar repositório |
| [x cb repo create](#x-cb-repo-create) | Criar repositório |
| [x cb repo edit](#x-cb-repo-edit) | Editar a configuração do repositório |
| [x cb repo tag](#x-cb-repo-tag) | Listar as tags do repositório |
| [x cb repo team](#x-cb-repo-team) | Gestão de equipas do repositório |
| [x cb repo rm](#x-cb-repo-rm) | Remover repositório |
| [x cb repo collaborator](#x-cb-repo-collaborator) | Gestão de colaboradores do repositório |
| [x cb repo branch](#x-cb-repo-branch) | Gestão de branches do repositório |
| [x cb repo pr](#x-cb-repo-pr) | Gestão de pull requests do repositório |
| [x cb repo hook](#x-cb-repo-hook) | Gestão de webhooks do repositório |
| [x cb repo release](#x-cb-repo-release) | Gestão de versões do repositório |


### x cb repo ls

Interface interativa para mostrar os repositórios do proprietário



`x cb repo ls` é um açúcar sintático que combina vários comandos para uma utilização conveniente
* `x cb user repo ls`
* `x cb org repo ls`



Se precisares de mais opções de controlo, usa estes comandos


- **Exemplos**:

Mostrar em lista os repositórios do utilizador atual

```sh
x cb repo ls
```

Listar os repositórios da organização através de uma interface interativa

```sh
x cb repo ls <org_path>
```

- **Utilização**:

```sh
x cb repo ls
```

### x cb repo ll

Tabela de terminal para mostrar os repositórios do proprietário


- **Utilização**:

```sh
x cb repo ll
```

### x cb repo info

Mostrar informações do repositório


- **Utilização**:

```sh
x cb repo info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositório&gt; |


### x cb repo cl

Clonar repositório


- **Utilização**:

```sh
x cb repo cl|clone <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;proprietário&gt;/&lt;repositório&gt; |


### x cb repo create

Criar repositório



`x cb repo create` é um açúcar sintático que combina vários comandos para uma utilização conveniente
* `x cb user repo create`
* `x cb org repo create`

Se precisares de mais opções de controlo ou de o usar em scripts, usa estes comandos


- **Exemplos**:

Criar um repositório público chamado x-cmd

```sh
x cb repo create --access public x-cmd
```

- **Utilização**:

```sh
x cb repo create <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


### x cb repo edit

Editar a configuração do repositório


- **Exemplos**:

Mudar o repositório x-cmd para um repositório privado

```sh
x cb repo edit --access private user/x-cmd
```

Mudar o nome do repositório "x-cmd" para "myrepo"

```sh
x cb repo edit --name myrepo user/x-cmd
```

- **Utilização**:

```sh
x cb repo edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;caminho_do_proprietário&gt;/&lt;caminho_do_repositório&gt; |


### x cb repo tag

Listar as tags do repositório


- **Utilização**:

```sh
x cb repo tag
```

### x cb repo team

Gestão de equipas do repositório


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x cb repo team ls](#x-cb-repo-team-ls) | Listar as equipas do repositório |
| [x cb repo team add](#x-cb-repo-team-add) | Adicionar uma equipa ao repositório |
| [x cb repo team rm](#x-cb-repo-team-rm) | Remover uma equipa do repositório |


### x cb repo team ls

Listar as equipas do repositório


- **Utilização**:

```sh
x cb repo team ls
```

### x cb repo team add

Adicionar uma equipa ao repositório


- **Exemplos**:

Adicionar uma equipa ao repositório &lt;repo&gt;

```sh
x cb repo team add --repo <owner/repo> --team <team_name>
```

- **Utilização**:

```sh
x cb repo team add
```

### x cb repo team rm

Remover uma equipa do repositório


- **Exemplos**:

Adicionar o repositório existente &lt;repo&gt; à equipa

```sh
x cb repo team rm --repo <owner/repo> --team <team_name>
```

- **Utilização**:

```sh
x cb repo team rm
```

### x cb repo rm

Remover repositório


- **Utilização**:

```sh
x cb repo rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;caminho_do_dono&gt;/&lt;caminho_do_repositório&gt; |


### x cb repo collaborator

Gestão de colaboradores do repositório


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x cb repo collaborator ls](#x-cb-repo-collaborator-ls) | Interface interativa para mostrar os colaboradores do repositório |
| [x cb repo collaborator ll](#x-cb-repo-collaborator-ll) | Tabela de terminal para mostrar os colaboradores do repositório |
| [x cb repo collaborator add](#x-cb-repo-collaborator-add) | Adicionar um colaborador ao repositório |
| [x cb repo collaborator edit](#x-cb-repo-collaborator-edit) | Editar a função do colaborador do repositório |
| [x cb repo collaborator rm](#x-cb-repo-collaborator-rm) | Remover um colaborador do repositório |


### x cb repo collaborator ls

Interface interativa para mostrar os colaboradores do repositório


- **Exemplos**:

Listar os colaboradores do repositório &lt;owner&gt;/&lt;repo&gt; com uma interface interativa

```sh
x cb repo collaborator ls --repo <owner>/<repo>
```

- **Utilização**:

```sh
x cb repo collaborator|c ls [FLAGS]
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


### x cb repo collaborator ll

Tabela de terminal para mostrar os colaboradores do repositório


- **Exemplos**:

Listar os colaboradores do repositório &lt;owner&gt;/&lt;repo&gt; com uma tabela de terminal

```sh
x cb repo collaborator ll --repo <owner>/<repo>
```

- **Utilização**:

```sh
x cb repo collaborator|c ll [FLAGS]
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


### x cb repo collaborator add

Adicionar um colaborador ao repositório


- **Exemplos**:

Adicionar o colaborador &lt;user&gt; a &lt;org&gt;/&lt;repo&gt;. E a permissão é push

```sh
x cb repo collaborator add --repo <org>/<repo> --permission push <user>
```

- **Utilização**:

```sh
x cb repo collaborator|c add <#1> <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho de login do utilizador |
| `#n` |  |


### x cb repo collaborator edit

Editar a função do colaborador do repositório


- **Utilização**:

```sh
x cb repo collaborator|c edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho de login do utilizador |


### x cb repo collaborator rm

Remover um colaborador do repositório


- **Utilização**:

```sh
x cb repo collaborator|c rm <#1> <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho de login do utilizador |
| `#n` |  |


### x cb repo branch

Gestão de branches do repositório


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x cb repo branch ls](#x-cb-repo-branch-ls) | Interface interativa para mostrar os branches do repositório |
| [x cb repo branch ll](#x-cb-repo-branch-ll) | Tabela de terminal mostra os branches do repositório |
| [x cb repo branch info](#x-cb-repo-branch-info) | Mostrar as informações detalhadas do branch |
| [x cb repo branch create](#x-cb-repo-branch-create) | Criar um branch do repositório |
| [x cb repo branch default](#x-cb-repo-branch-default) | Definir o branch predefinido do repositório |


### x cb repo branch ls

Interface interativa para mostrar os branches do repositório


- **Exemplos**:

Com uma interface interativa, listar todos os branches do repositório x-cmd/x-cmd

```sh
x cb repo branch ls -r x-cmd/x-cmd
```

- **Utilização**:

```sh
x cb repo branch ls
```

### x cb repo branch ll

Tabela de terminal mostra os branches do repositório


- **Exemplos**:

Com uma tabela de terminal, listar todos os branches do repositório x-cmd/x-cmd

```sh
x cb repo branch ll -r x-cmd/x-cmd
```

- **Utilização**:

```sh
x cb repo branch ll
```

### x cb repo branch info

Mostrar as informações detalhadas do branch


- **Exemplos**:

Listar os detalhes do branch main no repositório x-cmd/x-cmd

```sh
x cb repo branch info --repo x-cmd/x-cmd main
```

- **Utilização**:

```sh
x cb repo branch info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do branch |


### x cb repo branch create

Criar um branch do repositório


- **Utilização**:

```sh
x cb repo branch create
```

### x cb repo branch default

Definir o branch predefinido do repositório


- **Utilização**:

```sh
x cb repo branch default <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do branch |


### x cb repo pr

Gestão de pull requests do repositório


- **Exemplos**:

Listar os pull requests com estado aberto

```sh
x cb repo pr ls --state open --repo <owner/repo>
```

Criar um pull request no repositório x-cmd/x-cmd com o título "The bug is fixed"

```sh
x cb repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x cb repo pr ls](#x-cb-repo-pr-ls) | Listar pull requests |
| [x cb repo pr create](#x-cb-repo-pr-create) | Criar pull request |
| [x cb repo pr edit](#x-cb-repo-pr-edit) | Editar pull request |
| [x cb repo pr info](#x-cb-repo-pr-info) | Mostrar informações do pull request |
| [x cb repo pr merge](#x-cb-repo-pr-merge) | Fazer merge de pull request |
| [x cb repo pr view](#x-cb-repo-pr-view) | Usar o navegador para abrir o pull request |


### x cb repo pr ls

Listar pull requests


- **Exemplos**:

Listar pull requests com estado aberto

```sh
x fjo repo pr ls --state open --repo <owner/repo>
```

- **Utilização**:

```sh
x cb repo pr ls [OPTIONS] [FLAGS]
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


### x cb repo pr create

Criar pull request


- **Exemplos**:

Criou um pull request no repositório x-cmd/x-cmd com o título "The bug is fixed"

```sh
x fjo repo pr create --repo x-cmd/x-cmd --base develop --head main --title "The bug is fixed"
```

- **Utilização**:

```sh
x cb repo pr create [FLAGS]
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


### x cb repo pr edit

Editar pull request


- **Utilização**:

```sh
x cb repo pr edit|ed [OPTIONS] [FLAGS] <#1>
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


### x cb repo pr info

Mostrar informações do pull request


- **Utilização**:

```sh
x cb repo pr info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


### x cb repo pr merge

Fazer merge de pull request


- **Exemplos**:

Fazer squash merge do pull request &lt;pr_number&gt; em &lt;owner/repo&gt;

```sh
x fjo repo pr merge --repo <owner/repo> --merge_method squash <pr_number>
```

- **Utilização**:

```sh
x cb repo pr merge [OPTIONS] [FLAGS] <#1>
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


### x cb repo pr view

Usar o navegador para abrir o pull request


- **Utilização**:

```sh
x cb repo pr view <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | número do PR |


### x cb repo hook

Gestão de webhooks do repositório


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x cb repo hook ls](#x-cb-repo-hook-ls) | Listar os webhooks do repositório |
| [x cb repo hook create](#x-cb-repo-hook-create) | Criar um webhook do repositório |
| [x cb repo hook edit](#x-cb-repo-hook-edit) | Editar a configuração do webhook do repositório |
| [x cb repo hook info](#x-cb-repo-hook-info) | Mostrar as informações detalhadas do webhook do repositório |
| [x cb repo hook rm](#x-cb-repo-hook-rm) | Remover o webhook do repositório |


### x cb repo hook ls

Listar os webhooks do repositório


- **Utilização**:

```sh
x cb repo hook ls
```

### x cb repo hook create

Criar um webhook do repositório


- **Utilização**:

```sh
x cb repo hook create [OPTIONS] [FLAGS]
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


### x cb repo hook edit

Editar a configuração do webhook do repositório


- **Utilização**:

```sh
x cb repo hook edit|ed [OPTIONS] [FLAGS] <#1>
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


### x cb repo hook info

Mostrar as informações detalhadas do webhook do repositório


- **Utilização**:

```sh
x cb repo hook info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de webhooks |


### x cb repo hook rm

Remover o webhook do repositório


- **Utilização**:

```sh
x cb repo hook rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de webhooks |


### x cb repo release

Gestão de versões do repositório


- **Exemplos**:

Listar todas as versões publicadas do x-cmd

```sh
x cb repo release ls -r x-cmd/x-cmd
```

Criar uma versão para a tag v0.0.1 no repositório x-cmd/x-cmd

```sh
x cb repo release create --repo x-cmd/x-cmd --tag v0.0.1
```

Enviar o ficheiro &lt;file_path&gt; como anexo da versão &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x cb repo release attachment upload --repo <owner/repo> --release_id <release_id> <file_path>
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x cb repo release ls](#x-cb-repo-release-ls) | Listar as versões lançadas do repositório |
| [x cb repo release create](#x-cb-repo-release-create) | Criar uma versão lançada do repositório |
| [x cb repo release rm](#x-cb-repo-release-rm) | Remover uma versão lançada do repositório |
| [x cb repo release edit](#x-cb-repo-release-edit) | Atualizar as informações da versão lançada |
| [x cb repo release info](#x-cb-repo-release-info) | Mostrar as informações detalhadas do repositório |
| [x cb repo release latest](#x-cb-repo-release-latest) | Mostrar a versão lançada mais recente |
| [x cb repo release attachment](#x-cb-repo-release-attachment) | Gestão dos anexos das versões lançadas do repositório |


### x cb repo release ls

Listar as versões lançadas do repositório


- **Exemplos**:

Listar todas as versões lançadas do x-cmd

```sh
x cb repo release ls -r x-cmd/x-cmd
```

- **Utilização**:

```sh
x cb repo release ls
```

### x cb repo release create

Criar uma versão lançada do repositório


- **Exemplos**:

Criar uma versão lançada para a tag v0.0.1

```sh
x cb repo release create -r x-cmd/x-cmd --tag v0.0.1
```

Criar no branch main do x-cmd/x-cmd uma versão lançada com nome v1.1.0 e descrição '# v1.1.0'

```sh
x cb repo release create -r x-cmd/x-cmd --tag v1.1.0 --target_commitish test --body "# v1.1.0"
```

- **Utilização**:

```sh
x cb repo release create [FLAGS]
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


### x cb repo release rm

Remover uma versão lançada do repositório


- **Exemplos**:

Remover a versão lançada com ID &lt;release_id&gt; no repositório x-cmd/x-cmd

```sh
x cb repo release rm -r x-cmd/x-cmd <release_id>
```

- **Utilização**:

```sh
x cb repo release rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da versão |


### x cb repo release edit

Atualizar as informações da versão lançada


- **Exemplos**:

Editar a versão lançada com ID &lt;release_id&gt; como versão preliminar

```sh
x cb repo release edit -r x-cmd/x-cmd --prerelease <release_id>
```

- **Utilização**:

```sh
x cb repo release edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da versão |


### x cb repo release info

Mostrar as informações detalhadas do repositório


- **Exemplos**:

Mostrar as informações da versão lançada com ID &lt;release_id&gt; no repositório x-cmd/x-cmd

```sh
x cb repo release info -r x-cmd/x-cmd <release_id>
```

- **Utilização**:

```sh
x cb repo release info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da release |


### x cb repo release latest

Mostrar a versão lançada mais recente


- **Exemplos**:

Mostrar a versão lançada mais recente do x-cmd/x-cmd

```sh
x cb repo release latest -r x-cmd/x-cmd
```

- **Utilização**:

```sh
x cb repo release latest
```

### x cb repo release attachment

Gestão dos anexos das versões lançadas do repositório


- **Exemplos**:

Listar todos os anexos da versão lançada com ID &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x cb repo release attachment ls --repo <owner/repo> --release_id <release_id>
```

Enviar o ficheiro &lt;file_path&gt; como anexos da versão lançada &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x cb repo release attachment upload --repo <owner/repo> --release_id <release_id> <file_path>
```

Descarregar todos os anexos da versão lançada com ID &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x cb repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x cb repo release attachment ls](#x-cb-repo-release-attachment-ls) | Listar os anexos das versões lançadas do repositório |
| [x cb repo release attachment info](#x-cb-repo-release-attachment-info) | Obter as informações de um anexo de uma versão lançada do repositório |
| [x cb repo release attachment upload](#x-cb-repo-release-attachment-upload) | Enviar um anexo de uma versão lançada do repositório |
| [x cb repo release attachment edit](#x-cb-repo-release-attachment-edit) | Editar as informações do anexo de uma versão lançada do repositório |
| [x cb repo release attachment rm](#x-cb-repo-release-attachment-rm) | Eliminar um anexo de uma versão lançada do repositório |
| [x cb repo release attachment download](#x-cb-repo-release-attachment-download) | Descarregar os anexos especificados do repositório |
| [x cb repo release attachment downloadall](#x-cb-repo-release-attachment-downloadall) | Descarregar todos os anexos da versão lançada especificada |


### x cb repo release attachment ls

Listar os anexos das versões lançadas do repositório


- **Exemplos**:

Listar todos os anexos da versão lançada com ID &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x cb repo release attachment ls --repo <owner/repo> --release_id <release_id>
```

- **Utilização**:

```sh
x cb repo release attachment|asset ls
```

### x cb repo release attachment info

Obter as informações de um anexo de uma versão lançada do repositório


- **Exemplos**:

Mostrar as informações do anexo com ID &lt;attachment_id&gt; no repositório &lt;owner/repo&gt;

```sh
x cb repo release attachment info --repo <owner/repo> --release_id <release_id> <attachment_id>
```

- **Utilização**:

```sh
x cb repo release attachment|asset info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo |


### x cb repo release attachment upload

Enviar um anexo de uma versão lançada do repositório


- **Exemplos**:

Enviar o ficheiro &lt;file_path&gt; como anexos da versão lançada &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x cb repo release attachment upload --repo <owner/repo> --release_id <release_id> <file_path>
```

- **Utilização**:

```sh
x cb repo release attachment|asset upload <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do ficheiro anexo a ser enviado, stdin '-' |


### x cb repo release attachment edit

Editar as informações do anexo de uma versão lançada do repositório


- **Exemplos**:

Mudar o nome dos anexos no repositório &lt;owner/repo&gt;

```sh
x cb repo release attachment edit --repo <owner/repo> --release_id <release_id> --name <file_name> <attachment_id>
```

- **Utilização**:

```sh
x cb repo release attachment|asset edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo |


### x cb repo release attachment rm

Eliminar um anexo de uma versão lançada do repositório


- **Exemplos**:

Remover o anexo com ID &lt;attachment_id&gt; no repositório &lt;owner/repo&gt;

```sh
x cb repo release attachment rm --repo <owner/repo> --release_id <release_id> <attachment_id>
```

- **Utilização**:

```sh
x cb repo release attachment|asset rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo |


### x cb repo release attachment download

Descarregar os anexos especificados do repositório


- **Exemplos**:

Descarregar o anexo com ID &lt;attachment_id&gt; no repositório &lt;owner/repo&gt;

```sh
x cb repo release attachment download --repo <owner/repo> --release_id <release_id> <attachment_id>
```

- **Utilização**:

```sh
x cb repo release attachment|asset download <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do anexo |


### x cb repo release attachment downloadall

Descarregar todos os anexos da versão lançada especificada


- **Exemplos**:

Descarregar todos os anexos da versão lançada com ID &lt;release_id&gt; no repositório &lt;owner/repo&gt;

```sh
x cb repo release attachment downloadall --repo <owner/repo> <release_id>
```

- **Utilização**:

```sh
x cb repo release attachment|asset downloadall <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da release |
