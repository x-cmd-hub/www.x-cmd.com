---
url: /pt-br/mod/fjo/user.md
---
# x fjo user

Gerenciamento de usuários

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x fjo user info](#x-fjo-user-info) | Mostrar informações do usuário |
| [x fjo user repo](#x-fjo-user-repo) | Gerenciamento de repositórios do usuário |
| [x fjo user email](#x-fjo-user-email) | Listar os e-mails do usuário atual |


### x fjo user info

Mostrar informações do usuário


- **Exemplo**:

Mostrar informações do usuário atual

```sh
x fjo user info
```

Mostrar informações do usuário &lt;username&gt;

```sh
x fjo user info <username>
```

- **Uso**:

```sh
x fjo user info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | login do usuário |


### x fjo user repo

Gerenciamento de repositórios do usuário


- **Exemplo**:

Listar os repositórios do usuário atual usando uma UI interativa

```sh
x fjo user repo ls
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x fjo user repo ls](#x-fjo-user-repo-ls) | UI interativa para mostrar os repositórios do usuário |
| [x fjo user repo ll](#x-fjo-user-repo-ll) | Listar repositórios do usuário |
| [x fjo user repo create](#x-fjo-user-repo-create) | Criar um repositório para o usuário atual |


### x fjo user repo ls

UI interativa para mostrar os repositórios do usuário


- **Uso**:

```sh
x fjo user repo ls
```

### x fjo user repo ll

Listar repositórios do usuário


- **Uso**:

```sh
x fjo user repo ll
```

### x fjo user repo create

Criar um repositório para o usuário atual


- **Uso**:

```sh
x fjo user repo create <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do repositório |


### x fjo user email

Listar os e-mails do usuário atual


- **Uso**:

```sh
x fjo user email
```