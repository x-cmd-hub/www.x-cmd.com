---
url: /pt-pt/mod/cb/user.md
---
# x cb user

Gestão de utilizadores

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x cb user info](#x-cb-user-info) | Mostrar informações do utilizador |
| [x cb user repo](#x-cb-user-repo) | Gestão de repositórios do utilizador |
| [x cb user email](#x-cb-user-email) | Listar os e-mails do utilizador atual |


### x cb user info

Mostrar informações do utilizador


- **Exemplos**:

Mostrar informações do utilizador atual

```sh
x cb user info
```

Mostrar informações do utilizador &lt;username&gt;

```sh
x cb user info <username>
```

- **Utilização**:

```sh
x cb user info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | login do utilizador |


### x cb user repo

Gestão de repositórios do utilizador


- **Exemplos**:

Listar os repositórios do utilizador atual através de uma interface interativa

```sh
x cb user repo ls
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x cb user repo ls](#x-cb-user-repo-ls) | UI interativa para mostrar os repositórios do utilizador |
| [x cb user repo ll](#x-cb-user-repo-ll) | Listar repositórios do utilizador |
| [x cb user repo create](#x-cb-user-repo-create) | Criar repositório para o utilizador atual |


### x cb user repo ls

UI interativa para mostrar os repositórios do utilizador


- **Utilização**:

```sh
x cb user repo ls
```

### x cb user repo ll

Listar repositórios do utilizador


- **Utilização**:

```sh
x cb user repo ll
```

### x cb user repo create

Criar repositório para o utilizador atual


- **Utilização**:

```sh
x cb user repo create <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do repositório |


### x cb user email

Listar os e-mails do utilizador atual


- **Utilização**:

```sh
x cb user email
```