---
url: /pt-pt/mod/gh/team.md
---
# x gh team

gestão de equipas

## Exemplos

Listar as equipas do utilizador atual

```sh
x gh team ls
```

Listar as equipas da organização &lt;org_path&gt;

```sh
x gh team ls --org <org_path>
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gh team ls](#x-gh-team-ls) | Listar as equipas do utilizador atual ou da organização |
| [x gh team info](#x-gh-team-info) | Obter informações da equipa pelo nome |
| [x gh team create](#x-gh-team-create) | Criar uma equipa |
| [x gh team edit](#x-gh-team-edit) | Editar uma equipa |
| [x gh team rm](#x-gh-team-rm) | Eliminar uma equipa |
| [x gh team child](#x-gh-team-child) | Listar as subequipas da equipa especificada |
| [x gh team repo](#x-gh-team-repo) | Gestão de repositórios da equipa da organização |


### x gh team ls

Listar as equipas do utilizador atual ou da organização


- **Exemplos**:

Listar as equipas do utilizador atual

```sh
x gh team ls
```

Listar as equipas da organização &lt;org_path&gt;

```sh
x gh team ls --org <org_path>
```

- **Utilização**:

```sh
x gh team ls
```

### x gh team info

Obter informações da equipa pelo nome


- **Utilização**:

```sh
x gh team info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug da equipa |


### x gh team create

Criar uma equipa


- **Utilização**:

```sh
x gh team create <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da equipa |


### x gh team edit

Editar uma equipa


- **Utilização**:

```sh
x gh team edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug da equipa a editar |


### x gh team rm

Eliminar uma equipa


- **Utilização**:

```sh
x gh team rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug da equipa |


### x gh team child

Listar as subequipas da equipa especificada


- **Utilização**:

```sh
x gh team child <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug da equipa |


### x gh team repo

Gestão de repositórios da equipa da organização


- **Exemplos**:

Listar os repositórios de uma equipa visíveis para o utilizador autenticado

```sh
x gh team repo ls --org <org_path> --team <team_slug>
```

Adicionar os repositórios existentes &lt;repo_1&gt; &lt;repo_2&gt; à equipa

```sh
x gh team repo add --org <org_path> --team <team_slug> <repo_1> <repo_2>
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x gh team repo ls](#x-gh-team-repo-ls) | Listar os repositórios de uma equipa visíveis para o utilizador autenticado |
| [x gh team repo check](#x-gh-team-repo-check) | Verificar se a equipa tem permissão para o repositório |
| [x gh team repo add](#x-gh-team-repo-add) | Adicionar um repositório existente à equipa |
| [x gh team repo edit](#x-gh-team-repo-edit) | Atualizar as permissões da equipa no repositório |
| [x gh team repo rm](#x-gh-team-repo-rm) | Remover repositório da equipa da organização |


### x gh team repo ls

Listar os repositórios de uma equipa visíveis para o utilizador autenticado


- **Utilização**:

```sh
x gh team repo ls
```

### x gh team repo check

Verificar se a equipa tem permissão para o repositório


- **Utilização**:

```sh
x gh team repo check <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | 'Nome do repositório' |


### x gh team repo add

Adicionar um repositório existente à equipa


- **Exemplos**:

Adicionar os repositórios existentes &lt;repo_1&gt; &lt;repo_2&gt; à equipa

```sh
x gh team repo add --org <org_path> --team <team_slug> <repo_1> <repo_2>
```

- **Utilização**:

```sh
x gh team repo add <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | 'Nome do repositório' |


### x gh team repo edit

Atualizar as permissões da equipa no repositório


- **Utilização**:

```sh
x gh team repo edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | 'Nome do repositório' |


### x gh team repo rm

Remover repositório da equipa da organização


- **Utilização**:

```sh
x gh team repo rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | 'Nome do repositório' |
