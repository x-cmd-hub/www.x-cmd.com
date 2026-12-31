---
url: /pt-br/mod/cb/user.md
---
# x cb user

Gerenciamento de usuários

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x cb user info](#x-cb-user-info) | Exibir informações do usuário |
| [x cb user repo](#x-cb-user-repo) | Gerenciamento de repositórios do usuário |
| [x cb user email](#x-cb-user-email) | Listar os e-mails do usuário atual |


### x cb user info

Exibir informações do usuário


- **Exemplo**:

Exibir informações do usuário atual

```sh
x cb user info
```

Exibir informações do usuário &lt;username&gt;

```sh
x cb user info <username>
```

- **Uso**:

```sh
x cb user info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | login do usuário |


### x cb user repo

Gerenciamento de repositórios do usuário


- **Exemplo**:

Listar os repositórios do usuário atual usando uma interface interativa

```sh
x cb user repo ls
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x cb user repo ls](#x-cb-user-repo-ls) | UI interativa para mostrar os repositórios do usuário |
| [x cb user repo ll](#x-cb-user-repo-ll) | Listar repositórios do usuário |
| [x cb user repo create](#x-cb-user-repo-create) | Criar repositório para o usuário atual |


### x cb user repo ls

UI interativa para mostrar os repositórios do usuário


- **Uso**:

```sh
x cb user repo ls
```

### x cb user repo ll

Listar repositórios do usuário


- **Uso**:

```sh
x cb user repo ll
```

### x cb user repo create

Criar repositório para o usuário atual


- **Uso**:

```sh
x cb user repo create <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do repositório |


### x cb user email

Listar os e-mails do usuário atual


- **Uso**:

```sh
x cb user email
```