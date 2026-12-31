---
url: /pt-br/mod/gt/org.md
---
# x gt org

Gerenciamento de organizações

## Exemplo

Listar todas as organizações do usuário

```sh
x gt org ls
```

Adicionar o membro &lt;user&gt; a &lt;org&gt; e conceder-lhe privilégios de administrador

```sh
x gt org membership add --org <org> --role admin <user>
```

Listar todos os repositórios públicos de uma organização com UI interativa

```sh
x gt org repo ls --type public x-cmd
```

Criar o repositório &lt;repo_name&gt; na organização &lt;org_path&gt;

```sh
x gt org repo create <org_path>/<repo_name>
```

Ver issues fechadas com o rótulo "bug" na organização x-cmd

```sh
x gt org issue --labels bug --state closed --org x-cmd
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gt org ls](#x-gt-org-ls) | Listar todas as organizações |
| [x gt org info](#x-gt-org-info) | Mostrar informações da organização |
| [x gt org create](#x-gt-org-create) | Criar organização |
| [x gt org membership](#x-gt-org-membership) | gerenciamento de membros da organização |
| [x gt org repo](#x-gt-org-repo) | gerenciamento de repositórios da organização |
| [x gt org issue](#x-gt-org-issue) | listar as issues da organização |
| [x gt org apply](#x-gt-org-apply) | gerenciar a organização por configuração declarativa |


### x gt org ls

Listar todas as organizações


- **Exemplo**:

Listar todas as organizações do usuário

```sh
x gt org ls
```

- **Uso**:

```sh
x gt org ls
```

### x gt org info

Mostrar informações da organização


- **Exemplo**:

Ver as informações sobre a organização x-cmd

```sh
x gt org info x-cmd
```

- **Uso**:

```sh
x gt org info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho da organização |


### x gt org create

Criar organização


- **Exemplo**:

Criar uma organização chamada &lt;org&gt;

```sh
x gt org create <org>
```

- **Uso**:

```sh
x gt org create <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da organização |


### x gt org membership

gerenciamento de membros da organização


- **Exemplo**:

Listar todos os membros da organização com uma interface interativa

```sh
x gt org membership ls --org x-cmd
```

Adicionar o membro &lt;user&gt; a &lt;org&gt; e conceder-lhe privilégios de administrador

```sh
x gt org membership add --org <org> --role admin <user>
```

Remover o membro &lt;user&gt; da organização &lt;org&gt;

```sh
x gt org membership rm --org <org> <user>
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x gt org membership ls](#x-gt-org-membership-ls) | Mostrar a associação da organização com interface interativa |
| [x gt org membership ll](#x-gt-org-membership-ll) | Listar os membros da organização |
| [x gt org membership info](#x-gt-org-membership-info) | Mostrar informações de associação à equipe |
| [x gt org membership add](#x-gt-org-membership-add) | Adicionar membro à organização |
| [x gt org membership edit](#x-gt-org-membership-edit) | Atualizar a função de membro da organização |
| [x gt org membership rm](#x-gt-org-membership-rm) | Remover membro da organização |


### x gt org membership ls

Mostrar a associação da organização com interface interativa


- **Exemplo**:

Listar todos os membros da organização x-cmd com uma interface interativa

```sh
x gt org membership ls --org x-cmd
```

- **Uso**:

```sh
x gt org membership|member ls [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--org` &lt;org_path&gt; | Endereço do espaço da organização |
| `--role` &lt;all,member,admin"&gt; | Filtro de função de membro |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Quantidade de dados por página |
| `--json`, `-j` | Exibir dados JSON brutos |
| `--csv` | Exibir dados CSV |
| `--yml` | Exibir dados YML |


### x gt org membership ll

Listar os membros da organização


- **Exemplo**:

Listar todos os membros da organização x-cmd com uma tabela de terminal

```sh
x gt org membership ll --org x-cmd
```

- **Uso**:

```sh
x gt org membership|member ll [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--org` &lt;org_path&gt; | Endereço do espaço da organização |
| `--role` &lt;all,member,admin"&gt; | Filtro de função de membro |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Quantidade de dados por página |
| `--json`, `-j` | Exibir dados JSON brutos |
| `--csv` | Exibir dados CSV |
| `--yml` | Exibir dados YML |


### x gt org membership info

Mostrar informações de associação à equipe


- **Exemplo**:

Ver as informações do membro &lt;user&gt; na organização &lt;org&gt;

```sh
x gt org membership info --org <org> <user>
```

- **Uso**:

```sh
x gt org membership|member info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho de login do usuário |


### x gt org membership add

Adicionar membro à organização


- **Exemplo**:

Adicionar o membro &lt;user&gt; a &lt;org&gt;

```sh
x gt org membership add --org <org> <user>
```

Adicionar o membro &lt;user&gt; a &lt;org&gt; e conceder-lhe privilégios de administrador

```sh
x gt org membership add --org <org> --role admin <user>
```

- **Uso**:

```sh
x gt org membership|member add <#n> <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` |  |
| `#1` | Caminho de login do usuário |


### x gt org membership edit

Atualizar a função de membro da organização


- **Exemplo**:

Editar o membro &lt;user&gt; da organização &lt;org&gt; para privilégios de administrador

```sh
x gt org membership edit --org <org> --role admin <user>
```

- **Uso**:

```sh
x gt org membership|member edit|ed <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho de login do usuário |


### x gt org membership rm

Remover membro da organização


- **Exemplo**:

Remover o membro &lt;user&gt; da organização &lt;org&gt;

```sh
x gt org membership rm --org <org> <user>
```

- **Uso**:

```sh
x gt org membership|member rm <#1> <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho de login do usuário |
| `#n` |  |


### x gt org repo

gerenciamento de repositórios da organização


- **Exemplo**:

criar o repositório &lt;repo_name&gt; na organização &lt;org_path&gt;

```sh
x gt org repo create <org_path>/<repo_name>
```

mudar o repositório x-cmd para um repositório privado

```sh
x gt org repo edit --access private x-cmd/x-cmd
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x gt org repo ls](#x-gt-org-repo-ls) | mostrar os repositórios da organização com interface interativa |
| [x gt org repo ll](#x-gt-org-repo-ll) | listar os repositórios da organização |
| [x gt org repo create](#x-gt-org-repo-create) | criar repositório da organização |
| [x gt org repo edit](#x-gt-org-repo-edit) | editar a configuração do repositório da organização |


### x gt org repo ls

mostrar os repositórios da organização com interface interativa


- **Exemplo**:

listar todos os repositórios públicos de uma organização com interface interativa

```sh
x gt org repo ls --type public x-cmd
```

- **Uso**:

```sh
x gt org repo ls [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho da organização |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--type` &lt;all,private,public&gt; | filtrar por tipo |
| `--page` &lt;num&gt; | página alvo |
| `--per_page` &lt;num&gt; | número de dados por página |
| `--json`, `-j` | Exibir dados JSON brutos |


### x gt org repo ll

listar os repositórios da organização


- **Exemplo**:

listar todos os repositórios públicos de uma organização em tabela

```sh
x gt org repo ll --type public x-cmd
```

- **Uso**:

```sh
x gt org repo ll [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho da organização |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--type` &lt;all,private,public&gt; | filtrar por tipo |
| `--page` &lt;num&gt; | página alvo |
| `--per_page` &lt;num&gt; | número de dados por página |
| `--json`, `-j` | Exibir dados JSON brutos |


### x gt org repo create

criar repositório da organização


- **Exemplo**:

criar o repositório &lt;repo_name&gt; na organização &lt;org_path&gt;

```sh
x gt org repo create <org_path>/<repo_name>
```

criar o repositório &lt;repo_name&gt; na organização &lt;org_path&gt;

```sh
x gt org repo create --org <org_path> <repo_name>
```

- **Uso**:

```sh
x gt org repo create [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do repositório |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--org` &lt;org_path&gt; | Caminho do espaço da organização |
| `-p`, `--path` &lt;path&gt; | Caminho do repositório |
| `--description` &lt;desc&gt; | Descrição do repositório |
| `--homepage` &lt;url&gt; | Página inicial do repositório |
| `--gitignore_template` &lt;template_name&gt; | Modelo do Git Ignore |
| `--license_template` &lt;license_name&gt; | Modelo de licença |
| `--json`, `-j` | Exibir dados JSON brutos |
| `--no_issue` | Proibir issues do repositório |
| `--no_wiki` | Proibir o wiki do repositório |
| `--no_comment` | Proibir comentários no repositório |
| `--auto_init` | Inicializar o repositório com README |


### x gt org repo edit

editar a configuração do repositório da organização


- **Exemplo**:

mudar o repositório x-cmd para um repositório privado

```sh
x gt org repo edit --access private x-cmd/x-cmd
```

renomear o repositório "x-cmd" para "myrepo"

```sh
x gt org repo edit --name myrepo x-cmd/x-cmd
```

- **Uso**:

```sh
x gt org repo edit|ed [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--name` &lt;rename&gt; | Renomear repositório |
| `--access` &lt;private,public&gt; | Acesso ao repositório |
| `-p`, `--path` &lt;path&gt; | Caminho do repositório |
| `--description` &lt;desc&gt; | Descrição do repositório |
| `--homepage` &lt;url&gt; | Página inicial do repositório |
| `--default_branch` &lt;branch_name&gt; | Branch padrão do repositório |
| `--default_merge_method` &lt;way&gt; | Método padrão de merge de PR do repositório |
| `--no_issue` | Proibir issues do repositório |
| `--no_wiki` | Proibir wiki do repositório |
| `--no_comment` | Proibir comentários no repositório |
| `--no_security_hole` | Proibir acesso público às issues do repositório |
| `--no_pull_requests` | Proibir pull requests do repositório |
| `--no_online_edit` | Proibir edição online do repositório |
| `--no_lightweight_pr` | Proibir pull requests leves do repositório |
| `--yes`, `-y` | Ignorar a confirmação de acesso privado na linha de comando |
| `--json`, `-j` | Saída de dados JSON brutos |


### x gt org issue

listar as issues da organização


- **Exemplo**:

listar as issues da organização x-cmd

```sh
x gt org issue --org x-cmd
```

ver as issues fechadas com o rótulo "bug" na organização x-cmd

```sh
x gt org issue --labels bug --state closed --org x-cmd
```

- **Uso**:

```sh
x gt org issue [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--org` &lt;org_path&gt; | Caminho da organização |
| `--direction` &lt;asc,desc&gt; | Direção de classificação |
| `--sort` &lt;created,updated&gt; | Forma de classificação |
| `--state` &lt;open,progressing,closed,rejected&gt; | Estado da issue |
| `--filter` &lt;assigned,created,all&gt; | Filtro de issues |
| `--labels` &lt;label(separator ,)&gt; | Filtro de etiquetas |
| `--page` &lt;num&gt; | Página de destino |
| `--per_page` &lt;num&gt; | Quantidade de dados por página |
| `--json`, `-j` | Exibir dados JSON brutos |


### x gt org apply

gerenciar a organização por configuração declarativa


- **Exemplo**:

usar org.yml para gerenciar a organização por configuração declarativa

```sh
x gt org apply ./org.yml
```

usar org.yml para gerenciar a organização e atribuir o alias 'x-cmd-bot' ao usuário 'bot' da configuração

```sh
x gt org apply ./org.yml bot=x-cmd-bot
```

usar a configuração declarativa da entrada padrão para gerenciar a organização

```sh
cat ./org.yml | x gt org apply -
```

- **Uso**:

```sh
x gt org apply <#1> <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho do arquivo de declaração (yml, json), stdin '-' |
| `#n` | lista de nomes de alias |
