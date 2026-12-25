---
url: /pt-pt/mod/cb/team.md
---
# x cb team

Gestão de equipas

## Exemplos

Criar uma equipa com acesso ao código

```sh
x cb team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

Listar os repositórios de uma equipa

```sh
x cb team repo ls --id <team_id>
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x cb team ls](#x-cb-team-ls) | Listar as equipas atuais do utilizador ou da organização |
| [x cb team info](#x-cb-team-info) | Obter informações da equipa por nome |
| [x cb team create](#x-cb-team-create) | Para criar uma equipa |
| [x cb team edit](#x-cb-team-edit) | Para editar uma equipa |
| [x cb team rm](#x-cb-team-rm) | Para eliminar uma equipa |
| [x cb team repo](#x-cb-team-repo) | Gestão de repositórios das equipas da organização |
| [x cb team member](#x-cb-team-member) | Gestão de membros da equipa |


### x cb team ls

Listar as equipas atuais do utilizador ou da organização


- **Exemplos**:

Listar as equipas do utilizador atual

```sh
x cb team ls
```

Listar as equipas da organização &lt;org_path&gt;

```sh
x cb team ls --org <org_path>
```

- **Utilização**:

```sh
x cb team ls
```

### x cb team info

Obter informações da equipa por nome


- **Utilização**:

```sh
x cb team info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da equipa |


### x cb team create

Para criar uma equipa


- **Exemplos**:

Criar uma equipa que tenha acesso ao código

```sh
x cb team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

- **Utilização**:

```sh
x cb team create [OPTIONS] [FLAGS] <#1>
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


### x cb team edit

Para editar uma equipa


- **Utilização**:

```sh
x cb team edit|ed [OPTIONS] [FLAGS] <#1>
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


### x cb team rm

Para eliminar uma equipa


- **Utilização**:

```sh
x cb team rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | slug da equipa |


### x cb team repo

Gestão de repositórios das equipas da organização


- **Exemplos**:

Listar os repositórios de uma equipa

```sh
x cb team repo ls --id <team_id>
```

Adicionar o repositório existente &lt;repo&gt; à equipa

```sh
x cb team repo add --org <org_path> --id <team_id> <repo>
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x cb team repo ls](#x-cb-team-repo-ls) | Listar os repositórios de uma equipa |
| [x cb team repo add](#x-cb-team-repo-add) | Adicionar um repositório existente à equipa |
| [x cb team repo rm](#x-cb-team-repo-rm) | Remover o repositório da equipa da organização |


### x cb team repo ls

Listar os repositórios de uma equipa


- **Utilização**:

```sh
x cb team repo ls
```

### x cb team repo add

Adicionar um repositório existente à equipa


- **Exemplos**:

Adicionar o repositório existente &lt;repo&gt; à equipa

```sh
x cb team repo add --org <org_path> --id <team_id> <repo>
```

- **Utilização**:

```sh
x cb team repo add <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do repositório |


### x cb team repo rm

Remover o repositório da equipa da organização


- **Utilização**:

```sh
x cb team repo rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do repositório |


### x cb team member

Gestão de membros da equipa


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x cb team member ls](#x-cb-team-member-ls) | Mostrar os membros da organização com uma interface interativa |
| [x cb team member add](#x-cb-team-member-add) | Adicionar um membro da equipa |
| [x cb team member info](#x-cb-team-member-info) | Mostrar as informações dos membros da equipa |
| [x cb team member rm](#x-cb-team-member-rm) | Remover um membro da equipa |


### x cb team member ls

Mostrar os membros da organização com uma interface interativa


- **Exemplos**:

Listar todos os membros da equipa com uma interface interativa

```sh
x cb team member ls --team x-cmd/yy
```

- **Utilização**:

```sh
x cb team member ls
```

### x cb team member add

Adicionar um membro da equipa


- **Utilização**:

```sh
x cb team member add <#1> <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome de utilizador |
| `#n` |  |


### x cb team member info

Mostrar as informações dos membros da equipa


- **Utilização**:

```sh
x cb team member info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome de utilizador |


### x cb team member rm

Remover um membro da equipa


- **Utilização**:

```sh
x cb team member rm <#1> <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome de utilizador |
| `#n` |  |
