---
url: /pt-pt/mod/tea/org.md
---
# x tea org

gestão de organizações

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x tea org ls](#x-tea-org-ls) | Listar todas as organizações |
| [x tea org info](#x-tea-org-info) | Mostrar informações detalhadas da organização |
| [x tea org member](#x-tea-org-member) | Gerir a associação às organizações |
| [x tea org repo](#x-tea-org-repo) | Listar todos os repositórios |


### x tea org ls

Listar todas as organizações


- **Utilização**:

```sh
x tea org ls
```

### x tea org info

Mostrar informações detalhadas da organização


- **Exemplos**:

Listar os detalhes da organização x-cmd

```sh
x tea org info x-cmd
```

- **Utilização**:

```sh
x tea org info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho da organização |


### x tea org member

Gerir a associação às organizações


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x tea org member ls](#x-tea-org-member-ls) | Mostrar a associação à organização com uma UI interativa |
| [x tea org member ll](#x-tea-org-member-ll) | Listar os membros da organização |
| [x tea org member rm](#x-tea-org-member-rm) | Remover a associação à organização |


### x tea org member ls

Mostrar a associação à organização com uma UI interativa


- **Exemplos**:

Listar todos os membros da organização com uma UI interativa

```sh
x tea org membership ls --org mnnnx
```

- **Utilização**:

```sh
x tea org member|membership ls
```

### x tea org member ll

Listar os membros da organização


- **Exemplos**:

Listar todos os membros da organização com uma tabela de terminal

```sh
x tea org membership ll --org mnnnx
```

- **Utilização**:

```sh
x tea org member|membership ll
```

### x tea org member rm

Remover a associação à organização


- **Utilização**:

```sh
x tea org member|membership rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho de login do utilizador |


### x tea org repo

Listar todos os repositórios


- **Exemplos**:

Listar todos os repositórios privados de uma organização com uma UI interativa

```sh
x tea org repo ls x-cmd
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x tea org repo ls](#x-tea-org-repo-ls) | Mostrar os repositórios da organização com uma UI interativa |
| [x tea org repo ll](#x-tea-org-repo-ll) | Listar os repositórios da organização |
| [x tea org repo create](#x-tea-org-repo-create) | Criar um repositório na organização |


### x tea org repo ls

Mostrar os repositórios da organização com uma UI interativa


- **Utilização**:

```sh
x tea org repo ls <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho da organização |


### x tea org repo ll

Listar os repositórios da organização


- **Utilização**:

```sh
x tea org repo ll <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | caminho da organização |


### x tea org repo create

Criar um repositório na organização


- **Exemplos**:

Criar o repositório &lt;repo_name&gt; na organização &lt;org_path&gt;

```sh
x tea org repo create <org_path>/<repo_name>
```

Criar o repositório &lt;repo_name&gt; na organização &lt;org_path&gt;

```sh
x tea org repo create --org <org_path> <repo_name>
```

- **Utilização**:

```sh
x tea org repo create <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do repositório |
