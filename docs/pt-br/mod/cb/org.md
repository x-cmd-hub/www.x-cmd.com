---
url: /pt-br/mod/cb/org.md
---
# x cb org

Gerenciamento de organizações

## Exemplo

Listar todas as organizações do usuário

```sh
x cb org ls
```

Listar todos os membros da organização com uma UI interativa

```sh
x cb org membership ls --org x-cmd
```

Criar o repositório &lt;repo_name&gt; na organização &lt;org_path&gt;

```sh
x cb org repo create <org_path>/<repo_name>
```

Listar todos os repositórios de uma organização com uma UI interativa

```sh
x cb org repo ls x-cmd
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x cb org ls](#x-cb-org-ls) | Listar todas as organizações |
| [x cb org info](#x-cb-org-info) | Mostrar informações da organização |
| [x cb org member](#x-cb-org-member) | gerenciamento de membros da organização |
| [x cb org repo](#x-cb-org-repo) | gerenciamento de repositórios da organização |


### x cb org ls

Listar todas as organizações


- **Exemplo**:

Listar todas as organizações do usuário

```sh
x cb org ls
```

Listar todas as organizações do usuário &lt;user&gt;

```sh
x cb org ls --user <user>
```

- **Uso**:

```sh
x cb org ls
```

### x cb org info

Mostrar informações da organização


- **Exemplo**:

Listar os detalhes da organização x-cmd

```sh
x cb org info x-cmd
```

- **Uso**:

```sh
x cb org info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho da organização |


### x cb org member

gerenciamento de membros da organização


- **Exemplo**:

Listar todos os membros da organização com uma UI interativa

```sh
x cb org membership ls --org x-cmd
```

Remover o membro &lt;user&gt; da organização &lt;org&gt;

```sh
x cb org membership rm --org <org> <user>
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x cb org member ls](#x-cb-org-member-ls) | Mostrar a associação da organização com uma UI interativa |
| [x cb org member ll](#x-cb-org-member-ll) | Listar os membros da organização |
| [x cb org member rm](#x-cb-org-member-rm) | Remover a associação da organização |


### x cb org member ls

Mostrar a associação da organização com uma UI interativa


- **Exemplo**:

Listar todos os membros da organização x-cmd usando uma UI interativa

```sh
x cb org membership ls --org x-cmd
```

- **Uso**:

```sh
x cb org member|membership ls
```

### x cb org member ll

Listar os membros da organização


- **Exemplo**:

Listar todos os membros da organização x-cmd usando uma tabela no terminal

```sh
x fjo org membership ll --org x-cmd
```

- **Uso**:

```sh
x cb org member|membership ll
```

### x cb org member rm

Remover a associação da organização


- **Exemplo**:

Remover o membro &lt;user&gt; da organização &lt;org&gt;

```sh
x cb org membership rm --org <org> <user>
```

- **Uso**:

```sh
x cb org member|membership rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho de login do usuário |


### x cb org repo

gerenciamento de repositórios da organização


- **Exemplo**:

Criar o repositório &lt;repo_name&gt; na organização &lt;org_path&gt;

```sh
x cb org repo create <org_path>/<repo_name>
```

Mudar o repositório x-cmd para um repositório privado

```sh
x cb org repo edit --access private x-cmd/x-cmd
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x cb org repo ls](#x-cb-org-repo-ls) | Mostrar os repositórios da organização com uma UI interativa |
| [x cb org repo ll](#x-cb-org-repo-ll) | Listar os repositórios da organização |
| [x cb org repo create](#x-cb-org-repo-create) | Criar um repositório de organização |
| [x cb org repo edit](#x-cb-org-repo-edit) | Editar a configuração do repositório da organização |


### x cb org repo ls

Mostrar os repositórios da organização com uma UI interativa


- **Exemplo**:

Listar todos os repositórios de uma organização com uma UI interativa

```sh
x cb org repo ls x-cmd
```

- **Uso**:

```sh
x cb org repo ls <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho da organização |


### x cb org repo ll

Listar os repositórios da organização


- **Exemplo**:

Listar todos os repositórios de uma organização com uma tabela

```sh
x cb org repo ll x-cmd
```

- **Uso**:

```sh
x cb org repo ll <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho da organização |


### x cb org repo create

Criar um repositório de organização


- **Exemplo**:

Criar o repositório &lt;repo_name&gt; na organização &lt;org_path&gt;

```sh
x cb org repo create <org_path>/<repo_name>
```

Criar o repositório &lt;repo_name&gt; na organização &lt;org_path&gt;

```sh
x cb org repo create --org <org_path> <repo_name>
```

- **Uso**:

```sh
x cb org repo create <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do repositório |


### x cb org repo edit

Editar a configuração do repositório da organização


- **Exemplo**:

Mudar o repositório x-cmd para um repositório privado

```sh
x cb org repo edit --access private x-cmd/x-cmd
```

Renomear o repositório "x-cmd" para "myrepo"

```sh
x cb org repo edit --name myrepo x-cmd/x-cmd
```

- **Uso**:

```sh
x cb org repo edit|ed <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;caminho_do_proprietário&gt;/&lt;caminho_do_repositório&gt; |
