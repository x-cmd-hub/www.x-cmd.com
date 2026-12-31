---
url: /pt-br/mod/cb/team.md
---
# x cb team

Gerenciamento de equipes

## Exemplo

Criar uma equipe com acesso ao código

```sh
x cb team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

Listar os repositórios de uma equipe

```sh
x cb team repo ls --id <team_id>
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x cb team ls](#x-cb-team-ls) | Listar as equipes atuais do usuário ou da organização |
| [x cb team info](#x-cb-team-info) | Obter informações da equipe por nome |
| [x cb team create](#x-cb-team-create) | Para criar uma equipe |
| [x cb team edit](#x-cb-team-edit) | Para editar uma equipe |
| [x cb team rm](#x-cb-team-rm) | Para excluir uma equipe |
| [x cb team repo](#x-cb-team-repo) | Gerenciamento de repositórios das equipes da organização |
| [x cb team member](#x-cb-team-member) | Gerenciamento de membros da equipe |


### x cb team ls

Listar as equipes atuais do usuário ou da organização


- **Exemplo**:

Listar as equipes do usuário atual

```sh
x cb team ls
```

Listar as equipes da organização &lt;org_path&gt;

```sh
x cb team ls --org <org_path>
```

- **Uso**:

```sh
x cb team ls
```

### x cb team info

Obter informações da equipe por nome


- **Uso**:

```sh
x cb team info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da equipe |


### x cb team create

Para criar uma equipe


- **Exemplo**:

Criar uma equipe que tenha acesso ao código

```sh
x cb team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

- **Uso**:

```sh
x cb team create [OPTIONS] [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da equipe |


- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--units` &lt;units&gt; |  | Permitir acesso a seções do repositório |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--org` &lt;path&gt; | caminho da organização |
| `--description` &lt;desc&gt; | descrição da equipe |
| `--units_map` &lt;json&gt; | Permissões correspondentes à seção do repositório (parâmetro --units) |
| `--permission` &lt;permission&gt; | Permissões de acesso da equipe |
| `--can_create_org_repo` | Os membros podem criar novos repositórios na organização |
| `--includes_all_repositories` | A equipe tem acesso a todos os repositórios |
| `--json`, `-j` | gerar dados JSON brutos |


### x cb team edit

Para editar uma equipe


- **Uso**:

```sh
x cb team edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da equipe |


- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--units` &lt;units&gt; |  | Permitir acesso a seções do repositório |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--name` &lt;name&gt; | nome da equipe |
| `--description` &lt;desc&gt; | descrição da equipe |
| `--units_map` &lt;json&gt; | Permissões correspondentes à seção do repositório (parâmetro --units) |
| `--permission` &lt;permission&gt; | Permissões de acesso da equipe |
| `--can_create_org_repo` | Os membros podem criar novos repositórios na organização |
| `--includes_all_repositories` | A equipe tem acesso a todos os repositórios |
| `--json`, `-j` | gerar dados JSON brutos |


### x cb team rm

Para excluir uma equipe


- **Uso**:

```sh
x cb team rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | slug da equipe |


### x cb team repo

Gerenciamento de repositórios das equipes da organização


- **Exemplo**:

Listar os repositórios de uma equipe

```sh
x cb team repo ls --id <team_id>
```

Adicionar o repositório existente &lt;repo&gt; à equipe

```sh
x cb team repo add --org <org_path> --id <team_id> <repo>
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x cb team repo ls](#x-cb-team-repo-ls) | Listar os repositórios de uma equipe |
| [x cb team repo add](#x-cb-team-repo-add) | Adicionar um repositório existente à equipe |
| [x cb team repo rm](#x-cb-team-repo-rm) | Remover o repositório da equipe da organização |


### x cb team repo ls

Listar os repositórios de uma equipe


- **Uso**:

```sh
x cb team repo ls
```

### x cb team repo add

Adicionar um repositório existente à equipe


- **Exemplo**:

Adicionar o repositório existente &lt;repo&gt; à equipe

```sh
x cb team repo add --org <org_path> --id <team_id> <repo>
```

- **Uso**:

```sh
x cb team repo add <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do repositório |


### x cb team repo rm

Remover o repositório da equipe da organização


- **Uso**:

```sh
x cb team repo rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do repositório |


### x cb team member

Gerenciamento de membros da equipe


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x cb team member ls](#x-cb-team-member-ls) | Mostrar os membros da organização com uma interface interativa |
| [x cb team member add](#x-cb-team-member-add) | Adicionar um membro da equipe |
| [x cb team member info](#x-cb-team-member-info) | Mostrar as informações dos membros da equipe |
| [x cb team member rm](#x-cb-team-member-rm) | Remover um membro da equipe |


### x cb team member ls

Mostrar os membros da organização com uma interface interativa


- **Exemplo**:

Listar todos os membros da equipe com uma interface interativa

```sh
x cb team member ls --team x-cmd/yy
```

- **Uso**:

```sh
x cb team member ls
```

### x cb team member add

Adicionar um membro da equipe


- **Uso**:

```sh
x cb team member add <#1> <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome de usuário |
| `#n` |  |


### x cb team member info

Mostrar as informações dos membros da equipe


- **Uso**:

```sh
x cb team member info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome de usuário |


### x cb team member rm

Remover um membro da equipe


- **Uso**:

```sh
x cb team member rm <#1> <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome de usuário |
| `#n` |  |
