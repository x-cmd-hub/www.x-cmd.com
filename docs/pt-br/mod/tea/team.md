---
url: /pt-br/mod/tea/team.md
---
# x tea team

gerenciamento de equipes

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x tea team ls](#x-tea-team-ls) | Listar as equipes do usuário ou da organização atual |
| [x tea team info](#x-tea-team-info) | Obter informações da equipe por nome |
| [x tea team create](#x-tea-team-create) | Criar uma equipe |
| [x tea team edit](#x-tea-team-edit) | Editar uma equipe |
| [x tea team rm](#x-tea-team-rm) | Excluir uma equipe |
| [x tea team repo](#x-tea-team-repo) | Gerenciamento de repositórios de equipes da organização |
| [x tea team member](#x-tea-team-member) | Gerenciamento de membros da equipe |


### x tea team ls

Listar as equipes do usuário ou da organização atual


- **Exemplo**:

Listar as equipes do usuário atual

```sh
x tea team ls
```

Listar as equipes da organização &lt;org_path&gt;

```sh
x tea team ls --org <org_path>
```

- **Uso**:

```sh
x tea team ls
```

### x tea team info

Obter informações da equipe por nome


- **Uso**:

```sh
x tea team info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da equipe |


### x tea team create

Criar uma equipe


- **Exemplo**:

Criar uma equipe com acesso ao código

```sh
x tea team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

- **Uso**:

```sh
x tea team create [OPTIONS] [FLAGS] <#1>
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


### x tea team edit

Editar uma equipe


- **Uso**:

```sh
x tea team edit|ed [OPTIONS] [FLAGS] <#1>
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


### x tea team rm

Excluir uma equipe


- **Uso**:

```sh
x tea team rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | slug da equipe |


### x tea team repo

Gerenciamento de repositórios de equipes da organização


- **Exemplo**:

Listar os repositórios de uma equipe

```sh
x tea team repo ls --id <team_id>
```

Adicionar o repositório existente &lt;repo&gt; à equipe

```sh
x tea team repo add --org <org_path> --id <team_id> <repo>
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x tea team repo ls](#x-tea-team-repo-ls) | Listar os repositórios de uma equipe |
| [x tea team repo add](#x-tea-team-repo-add) | Adicionar um repositório existente à equipe |
| [x tea team repo rm](#x-tea-team-repo-rm) | Remover o repositório do time da organização |


### x tea team repo ls

Listar os repositórios de uma equipe


- **Uso**:

```sh
x tea team repo ls
```

### x tea team repo add

Adicionar um repositório existente à equipe


- **Exemplo**:

Adicionar o repositório existente &lt;repo&gt; à equipe

```sh
x tea team repo add --org <org_path> --id <team_id> <repo>
```

- **Uso**:

```sh
x tea team repo add <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do repositório |


### x tea team repo rm

Remover o repositório do time da organização


- **Uso**:

```sh
x tea team repo rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do repositório |


### x tea team member

Gerenciamento de membros da equipe


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x tea team member ls](#x-tea-team-member-ls) | Exibir os membros da organização em uma interface interativa |
| [x tea team member add](#x-tea-team-member-add) | Adicionar um membro à equipe |
| [x tea team member info](#x-tea-team-member-info) | Exibir informações do membro da equipe |
| [x tea team member rm](#x-tea-team-member-rm) | Remover um membro da equipe |


### x tea team member ls

Exibir os membros da organização em uma interface interativa


- **Exemplo**:

Listar todos os membros com uma interface interativa

```sh
x tea team member ls --team x-cmd/yy
```

- **Uso**:

```sh
x tea team member ls
```

### x tea team member add

Adicionar um membro à equipe


- **Uso**:

```sh
x tea team member add <#1> <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome de usuário |
| `#n` |  |


### x tea team member info

Exibir informações do membro da equipe


- **Uso**:

```sh
x tea team member info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome de usuário |


### x tea team member rm

Remover um membro da equipe


- **Uso**:

```sh
x tea team member rm <#1> <#n>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome de usuário |
| `#n` |  |
