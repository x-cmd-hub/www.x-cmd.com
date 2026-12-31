---
url: /pt-br/mod/fjo/org.md
---
# x fjo org

Gerenciamento de organizações

## Exemplo

Listar todas as organizações do usuário

```sh
x fjo org ls
```

Listar todos os membros da organização com uma interface interativa

```sh
x fjo org membership ls --org x-cmd
```

Criar o repositório &lt;repo_name&gt; na organização &lt;org_path&gt;

```sh
x fjo org repo create <org_path>/<repo_name>
```

Listar todos os repositórios de uma organização com interface interativa

```sh
x fjo org repo ls x-cmd
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x fjo org ls](#x-fjo-org-ls) | Listar todas as organizações |
| [x fjo org info](#x-fjo-org-info) | Mostrar informações da organização |
| [x fjo org member](#x-fjo-org-member) | gerenciamento de membros da organização |
| [x fjo org repo](#x-fjo-org-repo) | gerenciamento de repositórios da organização |


### x fjo org ls

Listar todas as organizações


- **Exemplo**:

Listar todas as organizações do usuário

```sh
x fjo org ls
```

Listar todas as organizações do usuário &lt;user&gt;

```sh
x fjo org ls --user <user>
```

- **Uso**:

```sh
x fjo org ls
```

### x fjo org info

Mostrar informações da organização


- **Exemplo**:

Listar os detalhes da organização x-cmd

```sh
x fjo org info x-cmd
```

- **Uso**:

```sh
x fjo org info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho da organização |


### x fjo org member

gerenciamento de membros da organização


- **Exemplo**:

Listar todos os membros da organização com uma UI interativa

```sh
x fjo org membership ls --org x-cmd
```

Remover o membro &lt;user&gt; da organização &lt;org&gt;

```sh
x fjo org membership rm --org <org> <user>
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x fjo org member ls](#x-fjo-org-member-ls) | Mostrar a associação da organização com uma UI interativa |
| [x fjo org member ll](#x-fjo-org-member-ll) | Listar os membros da organização |
| [x fjo org member rm](#x-fjo-org-member-rm) | Remover a associação da organização |


### x fjo org member ls

Mostrar a associação da organização com uma UI interativa


- **Exemplo**:

Listar todos os membros da organização x-cmd usando uma UI interativa

```sh
x fjo org membership ls --org x-cmd
```

- **Uso**:

```sh
x fjo org member|membership ls
```

### x fjo org member ll

Listar os membros da organização


- **Exemplo**:

Listar todos os membros da organização x-cmd usando uma tabela no terminal

```sh
x fjo org membership ll --org x-cmd
```

- **Uso**:

```sh
x fjo org member|membership ll
```

### x fjo org member rm

Remover a associação da organização


- **Exemplo**:

Remover o membro &lt;user&gt; da organização &lt;org&gt;

```sh
x fjo org membership rm --org <org> <user>
```

- **Uso**:

```sh
x fjo org member|membership rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho de login do usuário |


### x fjo org repo

gerenciamento de repositórios da organização


- **Exemplo**:

Criar o repositório &lt;repo_name&gt; na organização &lt;org_path&gt;

```sh
x fjo org repo create <org_path>/<repo_name>
```

Mudar o repositório x-cmd para um repositório privado

```sh
x fjo org repo edit --access private x-cmd/x-cmd
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x fjo org repo ls](#x-fjo-org-repo-ls) | Mostrar os repositórios da organização com uma UI interativa |
| [x fjo org repo ll](#x-fjo-org-repo-ll) | Listar os repositórios da organização |
| [x fjo org repo create](#x-fjo-org-repo-create) | Criar um repositório de organização |
| [x fjo org repo edit](#x-fjo-org-repo-edit) | Editar a configuração do repositório da organização |


### x fjo org repo ls

Mostrar os repositórios da organização com uma UI interativa


- **Exemplo**:

Listar todos os repositórios de uma organização com uma UI interativa

```sh
x fjo org repo ls x-cmd
```

- **Uso**:

```sh
x fjo org repo ls <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho da organização |


### x fjo org repo ll

Listar os repositórios da organização


- **Exemplo**:

Listar todos os repositórios de uma organização com uma tabela

```sh
x fjo org repo ll x-cmd
```

- **Uso**:

```sh
x fjo org repo ll <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho da organização |


### x fjo org repo create

Criar um repositório de organização


- **Exemplo**:

Criar o repositório &lt;repo_name&gt; na organização &lt;org_path&gt;

```sh
x fjo org repo create <org_path>/<repo_name>
```

Criar o repositório &lt;repo_name&gt; na organização &lt;org_path&gt;

```sh
x fjo org repo create --org <org_path> <repo_name>
```

- **Uso**:

```sh
x fjo org repo create <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do repositório |


### x fjo org repo edit

Editar a configuração do repositório da organização


- **Exemplo**:

Mudar o repositório x-cmd para um repositório privado

```sh
x fjo org repo edit --access private x-cmd/x-cmd
```

Renomear o repositório "x-cmd" para "myrepo"

```sh
x fjo org repo edit --name myrepo x-cmd/x-cmd
```

- **Uso**:

```sh
x fjo org repo edit|ed <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;caminho_do_proprietário&gt;/&lt;caminho_do_repositório&gt; |
