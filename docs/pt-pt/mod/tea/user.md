---
url: /pt-pt/mod/tea/user.md
---
# x tea user

gestão de utilizadores

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x tea user info](#x-tea-user-info) | Mostrar informações do utilizador |
| [x tea user repo](#x-tea-user-repo) | Gestão de repositórios do utilizador |
| [x tea user email](#x-tea-user-email) | Listar os e-mails do utilizador atual |


### x tea user info

Mostrar informações do utilizador


- **Exemplos**:

Mostrar informações do utilizador atual

```sh
x tea user info
```

Mostrar informações do utilizador &lt;username&gt;

```sh
x tea user info <username>
```

- **Utilização**:

```sh
x tea user info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | login do utilizador |


### x tea user repo

Gestão de repositórios do utilizador


- **Exemplos**:

Listar os repositórios do utilizador atual através de uma interface interativa

```sh
x tea user repo ls
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x tea user repo ls](#x-tea-user-repo-ls) | Mostrar os repositórios do utilizador com uma interface interativa |
| [x tea user repo ll](#x-tea-user-repo-ll) | Listar os repositórios do utilizador |
| [x tea user repo create](#x-tea-user-repo-create) | Criar um repositório para o utilizador atual |


### x tea user repo ls

Mostrar os repositórios do utilizador com uma interface interativa


- **Utilização**:

```sh
x tea user repo ls
```

### x tea user repo ll

Listar os repositórios do utilizador


- **Utilização**:

```sh
x tea user repo ll
```

### x tea user repo create

Criar um repositório para o utilizador atual


- **Utilização**:

```sh
x tea user repo create <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do repositório |


### x tea user email

Listar os e-mails do utilizador atual


- **Utilização**:

```sh
x tea user email
```