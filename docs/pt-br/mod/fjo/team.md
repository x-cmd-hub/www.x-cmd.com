---
url: /pt-br/mod/fjo/team.md
---
# x fjo team

Gerenciamento de equipes

## Exemplo

Criar uma equipe com acesso ao código

```sh
x fjo team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

Listar os repositórios de uma equipe

```sh
x fjo team repo ls --id <team_id>
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x fjo team ls](#x-fjo-team-ls) | Listar as equipes atuais do usuário ou da organização |
| [x fjo team info](#x-fjo-team-info) | Obter informações da equipe por nome |
| [x fjo team create](#x-fjo-team-create) | Para criar uma equipe |
| [x fjo team edit](#x-fjo-team-edit) | Para editar uma equipe |
| [x fjo team rm](#x-fjo-team-rm) | Para excluir uma equipe |
| [x fjo team repo](#x-fjo-team-repo) | Gerenciamento de repositórios das equipes da organização |
| [x fjo team member](#x-fjo-team-member) | Gerenciamento de membros da equipe |


### x fjo team ls

Listar as equipes atuais do usuário ou da organização


- **Exemplo**:

Listar as equipes do usuário atual

```sh
x fjo team ls
```

Listar as equipes da organização &lt;org_path&gt;

```sh
x fjo team ls --org <org_path>
```

- **Uso**:

```sh
x fjo team ls
```

### x fjo team info

Obter informações da equipe por nome


- **Uso**:

```sh
x fjo team info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da equipe |


### x fjo team create

Para criar uma equipe


- **Exemplo**:

Criar uma equipe que tenha acesso ao código

```sh
x fjo team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

- **Uso**:

```sh
x fjo team create [OPTIONS] [FLAGS] <#1>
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


### x fjo team edit

Para editar uma equipe


- **Uso**:

```sh
x fjo team edit|ed [OPTIONS] [FLAGS] <#1>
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


### x fjo team rm

Para excluir uma equipe


- **Uso**:

```sh
x fjo team rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | slug da equipe |


### x fjo team repo

Gerenciamento de repositórios das equipes da organização


- **Exemplo**:

Listar os repositórios de uma equipe

```sh
x fjo team repo ls --id <team_id>
```

Adicionar o repositório existente &lt;repo&gt; à equipe

```sh
x fjo team repo add --org <org_path> --id <team_id> <repo>
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x fjo team repo ls](#x-fjo-team-repo-ls) | Listar os repositórios de uma equipe |
| [x fjo team repo add](#x-fjo-team-repo-add) | Adicionar um repositório existente à equipe |
| [x fjo team repo rm](#x-fjo-team-repo-rm) | Remover o repositório da equipe da organização |


### x fjo team repo ls

Listar os repositórios de uma equipe


- **Uso**:

```sh
x fjo team repo ls
```

### x fjo team repo add

Adicionar um repositório existente à equipe


- **Exemplo**:

Adicionar o repositório existente &lt;repo&gt; à equipe

```sh
x fjo team repo add --org <org_path> --id <team_id> <repo>
```

- **Uso**:

```sh
x fjo team repo add <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do repositório |


### x fjo team repo rm

Remover o repositório da equipe da organização


- **Uso**:

```sh
x fjo team repo rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do repositório |


### x fjo team member

Gerenciamento de membros da equipe


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x fjo team member ls](#x-fjo-team-member-ls) | Mostrar os membros da organização com uma interface interativa |
| [x fjo team member add](#x-fjo-team-member-add) | Adicionar um membro da equipe |
| [x fjo team member info](#x-fjo-team-member-info) | Mostrar as informações dos membros da equipe |
| [x fjo team member rm](#x-fjo-team-member-rm) | Remover um membro da equipe |


### x fjo team member ls

Mostrar os membros da organização com uma interface interativa


- **Exemplo**:

Listar todos os membros da equipe com uma interface interativa

```sh
x fjo team member ls --team x-cmd/yy
```

- **Uso**:

```sh
x fjo team member ls
```

### x fjo team member add

Adicionar um membro da equipe


- **Uso**:

```sh
x fjo team member add <#1> <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome de usuário |
| `#n` |  |


### x fjo team member info

Mostrar as informações dos membros da equipe


- **Uso**:

```sh
x fjo team member info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome de usuário |


### x fjo team member rm

Remover um membro da equipe


- **Uso**:

```sh
x fjo team member rm <#1> <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome de usuário |
| `#n` |  |
