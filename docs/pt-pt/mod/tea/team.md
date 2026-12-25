---
url: /pt-pt/mod/tea/team.md
---
# x tea team

gestão de equipas

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x tea team ls](#x-tea-team-ls) | Listar as equipas do utilizador ou da organização atual |
| [x tea team info](#x-tea-team-info) | Obter informações da equipa por nome |
| [x tea team create](#x-tea-team-create) | Criar uma equipa |
| [x tea team edit](#x-tea-team-edit) | Editar uma equipa |
| [x tea team rm](#x-tea-team-rm) | Eliminar uma equipa |
| [x tea team repo](#x-tea-team-repo) | Gestão de repositórios de equipas da organização |
| [x tea team member](#x-tea-team-member) | Gestão de membros da equipa |


### x tea team ls

Listar as equipas do utilizador ou da organização atual


- **Exemplos**:

Listar as equipas do utilizador atual

```sh
x tea team ls
```

Listar as equipas da organização &lt;org_path&gt;

```sh
x tea team ls --org <org_path>
```

- **Utilização**:

```sh
x tea team ls
```

### x tea team info

Obter informações da equipa por nome


- **Utilização**:

```sh
x tea team info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da equipa |


### x tea team create

Criar uma equipa


- **Exemplos**:

Criar uma equipa com acesso ao código

```sh
x tea team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

- **Utilização**:

```sh
x tea team create [OPTIONS] [FLAGS] <#1>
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


### x tea team edit

Editar uma equipa


- **Utilização**:

```sh
x tea team edit|ed [OPTIONS] [FLAGS] <#1>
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


### x tea team rm

Eliminar uma equipa


- **Utilização**:

```sh
x tea team rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | slug da equipa |


### x tea team repo

Gestão de repositórios de equipas da organização


- **Exemplos**:

Listar os repositórios de uma equipa

```sh
x tea team repo ls --id <team_id>
```

Adicionar o repositório existente &lt;repo&gt; à equipa

```sh
x tea team repo add --org <org_path> --id <team_id> <repo>
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x tea team repo ls](#x-tea-team-repo-ls) | Listar os repositórios de uma equipa |
| [x tea team repo add](#x-tea-team-repo-add) | Adicionar um repositório existente à equipa |
| [x tea team repo rm](#x-tea-team-repo-rm) | Remover o repositório da equipa da organização |


### x tea team repo ls

Listar os repositórios de uma equipa


- **Utilização**:

```sh
x tea team repo ls
```

### x tea team repo add

Adicionar um repositório existente à equipa


- **Exemplos**:

Adicionar o repositório existente &lt;repo&gt; à equipa

```sh
x tea team repo add --org <org_path> --id <team_id> <repo>
```

- **Utilização**:

```sh
x tea team repo add <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do repositório |


### x tea team repo rm

Remover o repositório da equipa da organização


- **Utilização**:

```sh
x tea team repo rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do repositório |


### x tea team member

Gestão de membros da equipa


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x tea team member ls](#x-tea-team-member-ls) | Mostrar os membros da organização numa interface interativa |
| [x tea team member add](#x-tea-team-member-add) | Adicionar um membro à equipa |
| [x tea team member info](#x-tea-team-member-info) | Mostrar informações do membro da equipa |
| [x tea team member rm](#x-tea-team-member-rm) | Remover um membro da equipa |


### x tea team member ls

Mostrar os membros da organização numa interface interativa


- **Exemplos**:

Listar todos os membros com uma interface interativa

```sh
x tea team member ls --team x-cmd/yy
```

- **Utilização**:

```sh
x tea team member ls
```

### x tea team member add

Adicionar um membro à equipa


- **Utilização**:

```sh
x tea team member add <#1> <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome de utilizador |
| `#n` |  |


### x tea team member info

Mostrar informações do membro da equipa


- **Utilização**:

```sh
x tea team member info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome de utilizador |


### x tea team member rm

Remover um membro da equipa


- **Utilização**:

```sh
x tea team member rm <#1> <#n>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome de utilizador |
| `#n` |  |
