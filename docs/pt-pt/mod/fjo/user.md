---
url: /pt-pt/mod/fjo/user.md
---
# x fjo user

Gestão de utilizadores

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x fjo user info](#x-fjo-user-info) | Mostrar informações do utilizador |
| [x fjo user repo](#x-fjo-user-repo) | Gestão de repositórios do utilizador |
| [x fjo user email](#x-fjo-user-email) | Listar os e-mails do utilizador atual |


### x fjo user info

Mostrar informações do utilizador


- **Exemplos**:

Mostrar informações do utilizador atual

```sh
x fjo user info
```

Mostrar informações do utilizador &lt;username&gt;

```sh
x fjo user info <username>
```

- **Utilização**:

```sh
x fjo user info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | login do utilizador |


### x fjo user repo

Gestão de repositórios do utilizador


- **Exemplos**:

Listar os repositórios do utilizador atual usando uma UI interativa

```sh
x fjo user repo ls
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x fjo user repo ls](#x-fjo-user-repo-ls) | UI interativa para mostrar os repositórios do utilizador |
| [x fjo user repo ll](#x-fjo-user-repo-ll) | Listar repositórios do utilizador |
| [x fjo user repo create](#x-fjo-user-repo-create) | Criar um repositório para o utilizador atual |


### x fjo user repo ls

UI interativa para mostrar os repositórios do utilizador


- **Utilização**:

```sh
x fjo user repo ls
```

### x fjo user repo ll

Listar repositórios do utilizador


- **Utilização**:

```sh
x fjo user repo ll
```

### x fjo user repo create

Criar um repositório para o utilizador atual


- **Utilização**:

```sh
x fjo user repo create <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do repositório |


### x fjo user email

Listar os e-mails do utilizador atual


- **Utilização**:

```sh
x fjo user email
```