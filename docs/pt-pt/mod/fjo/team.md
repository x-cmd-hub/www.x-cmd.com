---
url: /pt-pt/mod/fjo/team.md
---
# x fjo team

Gestão de equipas

## Exemplos

Criar uma equipa com acesso ao código

```sh
x fjo team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

Listar os repositórios de uma equipa

```sh
x fjo team repo ls --id <team_id>
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x fjo team ls](#x-fjo-team-ls) | Listar as equipas atuais do utilizador ou da organização |
| [x fjo team info](#x-fjo-team-info) | Obter informações da equipa por nome |
| [x fjo team create](#x-fjo-team-create) | Para criar uma equipa |
| [x fjo team edit](#x-fjo-team-edit) | Para editar uma equipa |
| [x fjo team rm](#x-fjo-team-rm) | Para eliminar uma equipa |
| [x fjo team repo](#x-fjo-team-repo) | Gestão de repositórios das equipas da organização |
| [x fjo team member](#x-fjo-team-member) | Gestão de membros da equipa |


### x fjo team ls

Listar as equipas atuais do utilizador ou da organização


- **Exemplos**:

Listar as equipas do utilizador atual

```sh
x fjo team ls
```

Listar as equipas da organização &lt;org_path&gt;

```sh
x fjo team ls --org <org_path>
```

- **Utilização**:

```sh
x fjo team ls
```

### x fjo team info

Obter informações da equipa por nome


- **Utilização**:

```sh
x fjo team info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da equipa |


### x fjo team create

Para criar uma equipa


- **Exemplos**:

Criar uma equipa que tenha acesso ao código

```sh
x fjo team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

- **Utilização**:

```sh
x fjo team create [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome da equipa |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--units` &lt;units&gt; |  | Permitir acesso a secções do repositório |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--org` &lt;path&gt; | caminho da organização |
| `--description` &lt;desc&gt; | descrição da equipa |
| `--units_map` &lt;json&gt; | Permissões correspondentes à secção do repositório (parâmetro --units) |
| `--permission` &lt;permission&gt; | Permissões de acesso da equipa |
| `--can_create_org_repo` | Os membros podem criar novos repositórios na organização |
| `--includes_all_repositories` | A equipa tem acesso a todos os repositórios |
| `--json`, `-j` | gerar dados JSON em bruto |


### x fjo team edit

Para editar uma equipa


- **Utilização**:

```sh
x fjo team edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da equipa |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--units` &lt;units&gt; |  | Permitir acesso a secções do repositório |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--name` &lt;name&gt; | nome da equipa |
| `--description` &lt;desc&gt; | descrição da equipa |
| `--units_map` &lt;json&gt; | Permissões correspondentes à secção do repositório (parâmetro --units) |
| `--permission` &lt;permission&gt; | Permissões de acesso da equipa |
| `--can_create_org_repo` | Os membros podem criar novos repositórios na organização |
| `--includes_all_repositories` | A equipa tem acesso a todos os repositórios |
| `--json`, `-j` | gerar dados JSON em bruto |


### x fjo team rm

Para eliminar uma equipa


- **Utilização**:

```sh
x fjo team rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | slug da equipa |


### x fjo team repo

Gestão de repositórios das equipas da organização


- **Exemplos**:

Listar os repositórios de uma equipa

```sh
x fjo team repo ls --id <team_id>
```

Adicionar o repositório existente &lt;repo&gt; à equipa

```sh
x fjo team repo add --org <org_path> --id <team_id> <repo>
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x fjo team repo ls](#x-fjo-team-repo-ls) | Listar os repositórios de uma equipa |
| [x fjo team repo add](#x-fjo-team-repo-add) | Adicionar um repositório existente à equipa |
| [x fjo team repo rm](#x-fjo-team-repo-rm) | Remover o repositório da equipa da organização |


### x fjo team repo ls

Listar os repositórios de uma equipa


- **Utilização**:

```sh
x fjo team repo ls
```

### x fjo team repo add

Adicionar um repositório existente à equipa


- **Exemplos**:

Adicionar o repositório existente &lt;repo&gt; à equipa

```sh
x fjo team repo add --org <org_path> --id <team_id> <repo>
```

- **Utilização**:

```sh
x fjo team repo add <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do repositório |


### x fjo team repo rm

Remover o repositório da equipa da organização


- **Utilização**:

```sh
x fjo team repo rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do repositório |


### x fjo team member

Gestão de membros da equipa


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x fjo team member ls](#x-fjo-team-member-ls) | Mostrar os membros da organização com uma interface interativa |
| [x fjo team member add](#x-fjo-team-member-add) | Adicionar um membro da equipa |
| [x fjo team member info](#x-fjo-team-member-info) | Mostrar as informações dos membros da equipa |
| [x fjo team member rm](#x-fjo-team-member-rm) | Remover um membro da equipa |


### x fjo team member ls

Mostrar os membros da organização com uma interface interativa


- **Exemplos**:

Listar todos os membros da equipa com uma interface interativa

```sh
x fjo team member ls --team x-cmd/yy
```

- **Utilização**:

```sh
x fjo team member ls
```

### x fjo team member add

Adicionar um membro da equipa


- **Utilização**:

```sh
x fjo team member add <#1> <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome de utilizador |
| `#n` |  |


### x fjo team member info

Mostrar as informações dos membros da equipa


- **Utilização**:

```sh
x fjo team member info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome de utilizador |


### x fjo team member rm

Remover um membro da equipa


- **Utilização**:

```sh
x fjo team member rm <#1> <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome de utilizador |
| `#n` |  |
