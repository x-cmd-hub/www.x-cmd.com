---
url: /pt-br/mod/gh/org.md
---
# x gh org

gerenciamento de organizações

## Exemplo

Listar todas as organizações do usuário

```sh
x gh org ls
```

Adicionar o membro &lt;user&gt; a &lt;org&gt; e conceder-lhe privilégios de administrador

```sh
x gh org membership add --org <org> --role admin <user>
```

Listar todos os repositórios públicos de uma organização com interface interativa

```sh
x gh org repo ls --type public x-cmd
```

Criar o repositório &lt;repo_name&gt; na organização &lt;org_path&gt;

```sh
x gh org repo create <org_path>/<repo_name>
```

Ver issues fechados com o rótulo "bug" na organização x-cmd

```sh
x gh org issue --labels bug --state closed --org x-cmd
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gh org ls](#x-gh-org-ls) | Listar todas as organizações |
| [x gh org info](#x-gh-org-info) | Mostrar informações da organização |
| [x gh org membership](#x-gh-org-membership) | gerenciamento de membros da organização |
| [x gh org repo](#x-gh-org-repo) | gerenciamento de repositórios da organização |
| [x gh org issue](#x-gh-org-issue) | listar as issues da organização |
| [x gh org apply](#x-gh-org-apply) | gerenciar a organização por configuração declarativa |


### x gh org ls

Listar todas as organizações


- **Exemplo**:

Listar todas as organizações do usuário

```sh
x gh org ls
```

Listar todas as organizações de &lt;user&gt;

```sh
x gh org ls --user <user>
```

- **Uso**:

```sh
x gh org ls
```

### x gh org info

Mostrar informações da organização


- **Exemplo**:

Ver as informações sobre a organização x-cmd

```sh
x gh org info x-cmd
```

- **Uso**:

```sh
x gh org info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho da organização |


### x gh org membership

gerenciamento de membros da organização


- **Exemplo**:

Listar todos os membros da organização com uma interface interativa

```sh
x gh org membership ls --org x-cmd
```

Adicionar o membro &lt;user&gt; a &lt;org&gt; e conceder-lhe privilégios de administrador

```sh
x gh org membership add --org <org> --role admin <user>
```

Remover o membro &lt;user&gt; da organização &lt;org&gt;

```sh
x gh org membership rm --org <org> <user>
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x gh org membership ls](#x-gh-org-membership-ls) | Mostrar a associação da organização com interface interativa |
| [x gh org membership ll](#x-gh-org-membership-ll) | Listar os membros da organização |
| [x gh org membership add](#x-gh-org-membership-add) | Adicionar membro à organização |
| [x gh org membership edit](#x-gh-org-membership-edit) | Atualizar a função de membro da organização |
| [x gh org membership info](#x-gh-org-membership-info) | Mostrar informações de associação à equipe |
| [x gh org membership rm](#x-gh-org-membership-rm) | Remover membro da organização |


### x gh org membership ls

Mostrar a associação da organização com interface interativa


- **Exemplo**:

Listar todos os membros da organização x-cmd com uma interface interativa

```sh
x gh org membership ls --org x-cmd
```

- **Uso**:

```sh
x gh org membership|member ls
```

### x gh org membership ll

Listar os membros da organização


- **Exemplo**:

Listar todos os membros da organização x-cmd com uma tabela de terminal

```sh
x gh org membership ll --org x-cmd
```

- **Uso**:

```sh
x gh org membership|member ll
```

### x gh org membership add

Adicionar membro à organização


- **Exemplo**:

Adicionar o membro &lt;user&gt; a &lt;org&gt;

```sh
x gh org membership add --org <org> <user>
```

Adicionar o membro &lt;user&gt; a &lt;org&gt; e conceder-lhe privilégios de administrador

```sh
x gh org membership add --org <org> --role admin <user>
```

- **Uso**:

```sh
x gh org membership|member add <#n> <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#n` | caminho de login do usuário |
| `#1` | caminho de login do usuário |


### x gh org membership edit

Atualizar a função de membro da organização


- **Exemplo**:

Editar o membro &lt;user&gt; da organização &lt;org&gt; para privilégios de administrador

```sh
x gh org membership edit --org <org> --role admin <user>
```

- **Uso**:

```sh
x gh org membership|member edit|ed <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho de login do usuário |


### x gh org membership info

Mostrar informações de associação à equipe


- **Exemplo**:

Ver as informações do membro &lt;user&gt; na organização &lt;org&gt;

```sh
x gh org membership info --org <org> <user>
```

- **Uso**:

```sh
x gh org membership|member info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho de login do usuário |


### x gh org membership rm

Remover membro da organização


- **Exemplo**:

Remover o membro &lt;user&gt; da organização &lt;org&gt;

```sh
x gh org membership rm --org <org> <user>
```

- **Uso**:

```sh
x gh org membership|member rm <#1> <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho de login do usuário |
| `#n` | caminho de login do usuário |


### x gh org repo

gerenciamento de repositórios da organização


- **Exemplo**:

criar o repositório &lt;repo_name&gt; na organização &lt;org_path&gt;

```sh
x gh org repo create <org_path>/<repo_name>
```

mudar o repositório x-cmd para um repositório privado

```sh
x gh org repo edit --access private x-cmd/x-cmd
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x gh org repo ls](#x-gh-org-repo-ls) | mostrar os repositórios da organização com interface interativa |
| [x gh org repo ll](#x-gh-org-repo-ll) | listar os repositórios da organização |
| [x gh org repo create](#x-gh-org-repo-create) | criar repositório da organização |
| [x gh org repo edit](#x-gh-org-repo-edit) | editar a configuração do repositório da organização |


### x gh org repo ls

mostrar os repositórios da organização com interface interativa



::: tip O `--type` retorna o tipo de repositório especificado:
* forks: Retorna repositórios do tipo fork
* sources: Retorna repositórios de código próprios, exceto os do tipo fork
* member: Retorna repositórios como membro
:::


- **Exemplo**:

listar todos os repositórios públicos de uma organização com interface interativa

```sh
x gh org repo ls --type public x-cmd
```

- **Uso**:

```sh
x gh org repo ls <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho da organização |


### x gh org repo ll

listar os repositórios da organização



::: tip O `--type` retorna o tipo de repositório especificado:
* forks: Retorna repositórios do tipo fork
* sources: Retorna repositórios de código próprios, exceto os do tipo fork
* member: Retorna repositórios como membro
:::


- **Exemplo**:

listar todos os repositórios públicos de uma organização em tabela

```sh
x gh org repo ll --type public x-cmd
```

- **Uso**:

```sh
x gh org repo ll <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho da organização |


### x gh org repo create

criar repositório da organização


- **Exemplo**:

criar o repositório &lt;repo_name&gt; na organização &lt;org_path&gt;

```sh
x gh org repo create <org_path>/<repo_name>
```

criar o repositório &lt;repo_name&gt; na organização &lt;org_path&gt;

```sh
x gh org repo create --org <org_path> <repo_name>
```

- **Uso**:

```sh
x gh org repo create <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do repositório |


### x gh org repo edit

editar a configuração do repositório da organização


- **Exemplo**:

mudar o repositório x-cmd para um repositório privado

```sh
x gh org repo edit --access private x-cmd/x-cmd
```

renomear o repositório "x-cmd" para "myrepo"

```sh
x gh org repo edit --name myrepo x-cmd/x-cmd
```

- **Uso**:

```sh
x gh org repo edit|ed <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | '&lt;caminho_do_dono&gt;/&lt;caminho_do_repositório&gt;' |


### x gh org issue

listar as issues da organização


- **Exemplo**:

listar as issues da organização x-cmd

```sh
x gh org issue --org x-cmd
```

ver as issues fechadas com o rótulo "bug" na organização x-cmd

```sh
x gh org issue --labels bug --state closed --org x-cmd
```

- **Uso**:

```sh
x gh org issue
```

### x gh org apply

gerenciar a organização por configuração declarativa


- **Exemplo**:

usar org.yml para gerenciar a organização por configuração declarativa

```sh
x gh org apply ./org.yml
```

usar org.yml para gerenciar a organização e substituir o nome de alias do usuário 'bot' da configuração por 'x-cmd-bot'

```sh
x gh org apply ./org.yml bot=x-cmd-bot
```

usar a configuração declarativa da entrada padrão para gerenciar a organização

```sh
cat ./org.yml | x gh org apply -
```

- **Uso**:

```sh
x gh org apply <#1> <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho do arquivo de declaração (yml, json), stdin '-' |
| `#n` | lista de substituições de alias |
