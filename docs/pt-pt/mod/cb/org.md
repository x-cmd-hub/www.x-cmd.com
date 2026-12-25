---
url: /pt-pt/mod/cb/org.md
---
# x cb org

Gestão de organizações

## Exemplos

Listar todas as organizações do utilizador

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

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x cb org ls](#x-cb-org-ls) | Listar todas as organizações |
| [x cb org info](#x-cb-org-info) | Mostrar informações da organização |
| [x cb org member](#x-cb-org-member) | gestão de membros da organização |
| [x cb org repo](#x-cb-org-repo) | gestão de repositórios da organização |


### x cb org ls

Listar todas as organizações


- **Exemplos**:

Listar todas as organizações do utilizador

```sh
x cb org ls
```

Listar todas as organizações do utilizador &lt;user&gt;

```sh
x cb org ls --user <user>
```

- **Utilização**:

```sh
x cb org ls
```

### x cb org info

Mostrar informações da organização


- **Exemplos**:

Listar os detalhes da organização x-cmd

```sh
x cb org info x-cmd
```

- **Utilização**:

```sh
x cb org info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho da organização |


### x cb org member

gestão de membros da organização


- **Exemplos**:

Listar todos os membros da organização com uma UI interativa

```sh
x cb org membership ls --org x-cmd
```

Remover o membro &lt;user&gt; da organização &lt;org&gt;

```sh
x cb org membership rm --org <org> <user>
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x cb org member ls](#x-cb-org-member-ls) | Mostrar a associação da organização com uma UI interativa |
| [x cb org member ll](#x-cb-org-member-ll) | Listar os membros da organização |
| [x cb org member rm](#x-cb-org-member-rm) | Remover a associação da organização |


### x cb org member ls

Mostrar a associação da organização com uma UI interativa


- **Exemplos**:

Listar todos os membros da organização x-cmd com uma UI interativa

```sh
x cb org membership ls --org x-cmd
```

- **Utilização**:

```sh
x cb org member|membership ls
```

### x cb org member ll

Listar os membros da organização


- **Exemplos**:

Listar todos os membros da organização x-cmd numa tabela no terminal

```sh
x fjo org membership ll --org x-cmd
```

- **Utilização**:

```sh
x cb org member|membership ll
```

### x cb org member rm

Remover a associação da organização


- **Exemplos**:

Remover o membro &lt;user&gt; da organização &lt;org&gt;

```sh
x cb org membership rm --org <org> <user>
```

- **Utilização**:

```sh
x cb org member|membership rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho de login do utilizador |


### x cb org repo

gestão de repositórios da organização


- **Exemplos**:

Criar o repositório &lt;repo_name&gt; na organização &lt;org_path&gt;

```sh
x cb org repo create <org_path>/<repo_name>
```

Mudar o repositório x-cmd para um repositório privado

```sh
x cb org repo edit --access private x-cmd/x-cmd
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x cb org repo ls](#x-cb-org-repo-ls) | Mostrar os repositórios da organização com uma UI interativa |
| [x cb org repo ll](#x-cb-org-repo-ll) | Listar os repositórios da organização |
| [x cb org repo create](#x-cb-org-repo-create) | Criar um repositório de organização |
| [x cb org repo edit](#x-cb-org-repo-edit) | Editar a configuração do repositório da organização |


### x cb org repo ls

Mostrar os repositórios da organização com uma UI interativa


- **Exemplos**:

Listar todos os repositórios de uma organização com uma UI interativa

```sh
x cb org repo ls x-cmd
```

- **Utilização**:

```sh
x cb org repo ls <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho da organização |


### x cb org repo ll

Listar os repositórios da organização


- **Exemplos**:

Listar todos os repositórios de uma organização numa tabela

```sh
x cb org repo ll x-cmd
```

- **Utilização**:

```sh
x cb org repo ll <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho da organização |


### x cb org repo create

Criar um repositório de organização


- **Exemplos**:

Criar o repositório &lt;repo_name&gt; na organização &lt;org_path&gt;

```sh
x cb org repo create <org_path>/<repo_name>
```

Criar o repositório &lt;repo_name&gt; na organização &lt;org_path&gt;

```sh
x cb org repo create --org <org_path> <repo_name>
```

- **Utilização**:

```sh
x cb org repo create <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do repositório |


### x cb org repo edit

Editar a configuração do repositório da organização


- **Exemplos**:

Mudar o repositório x-cmd para um repositório privado

```sh
x cb org repo edit --access private x-cmd/x-cmd
```

Mudar o nome do repositório "x-cmd" para "myrepo"

```sh
x cb org repo edit --name myrepo x-cmd/x-cmd
```

- **Utilização**:

```sh
x cb org repo edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;caminho_do_proprietário&gt;/&lt;caminho_do_repositório&gt; |
