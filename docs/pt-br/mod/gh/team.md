---
url: /pt-br/mod/gh/team.md
---
# x gh team

gerenciamento de equipes

## Exemplo

Listar os times do usuário atual

```sh
x gh team ls
```

Listar os times da organização &lt;org_path&gt;

```sh
x gh team ls --org <org_path>
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gh team ls](#x-gh-team-ls) | Listar os times do usuário atual ou da organização |
| [x gh team info](#x-gh-team-info) | Obter informações do time pelo nome |
| [x gh team create](#x-gh-team-create) | Criar um time |
| [x gh team edit](#x-gh-team-edit) | Editar um time |
| [x gh team rm](#x-gh-team-rm) | Excluir um time |
| [x gh team child](#x-gh-team-child) | Listar os sub-times do time especificado |
| [x gh team repo](#x-gh-team-repo) | Gerenciamento de repositórios do time da organização |


### x gh team ls

Listar os times do usuário atual ou da organização


- **Exemplo**:

Listar os times do usuário atual

```sh
x gh team ls
```

Listar os times da organização &lt;org_path&gt;

```sh
x gh team ls --org <org_path>
```

- **Uso**:

```sh
x gh team ls
```

### x gh team info

Obter informações do time pelo nome


- **Uso**:

```sh
x gh team info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug do time |


### x gh team create

Criar um time


- **Uso**:

```sh
x gh team create <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do time |


### x gh team edit

Editar um time


- **Uso**:

```sh
x gh team edit|ed <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug do time a editar |


### x gh team rm

Excluir um time


- **Uso**:

```sh
x gh team rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug do time |


### x gh team child

Listar os sub-times do time especificado


- **Uso**:

```sh
x gh team child <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Slug do time |


### x gh team repo

Gerenciamento de repositórios do time da organização


- **Exemplo**:

Listar os repositórios de um time visíveis para o usuário autenticado

```sh
x gh team repo ls --org <org_path> --team <team_slug>
```

Adicionar os repositórios existentes &lt;repo_1&gt; &lt;repo_2&gt; ao time

```sh
x gh team repo add --org <org_path> --team <team_slug> <repo_1> <repo_2>
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x gh team repo ls](#x-gh-team-repo-ls) | Listar os repositórios de um time visíveis para o usuário autenticado |
| [x gh team repo check](#x-gh-team-repo-check) | Verificar se o time tem permissão para o repositório |
| [x gh team repo add](#x-gh-team-repo-add) | Adicionar um repositório existente ao time |
| [x gh team repo edit](#x-gh-team-repo-edit) | Atualizar as permissões do time no repositório |
| [x gh team repo rm](#x-gh-team-repo-rm) | Remover repositório do time da organização |


### x gh team repo ls

Listar os repositórios de um time visíveis para o usuário autenticado


- **Uso**:

```sh
x gh team repo ls
```

### x gh team repo check

Verificar se o time tem permissão para o repositório


- **Uso**:

```sh
x gh team repo check <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | 'Nome do repositório' |


### x gh team repo add

Adicionar um repositório existente ao time


- **Exemplo**:

Adicionar os repositórios existentes &lt;repo_1&gt; &lt;repo_2&gt; ao time

```sh
x gh team repo add --org <org_path> --team <team_slug> <repo_1> <repo_2>
```

- **Uso**:

```sh
x gh team repo add <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | 'Nome do repositório' |


### x gh team repo edit

Atualizar as permissões do time no repositório


- **Uso**:

```sh
x gh team repo edit|ed <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | 'Nome do repositório' |


### x gh team repo rm

Remover repositório do time da organização


- **Uso**:

```sh
x gh team repo rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | 'Nome do repositório' |
