---
url: /pt-br/mod/tea/user.md
---
# x tea user

gerenciamento de usuários

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x tea user info](#x-tea-user-info) | Mostrar informações do usuário |
| [x tea user repo](#x-tea-user-repo) | Gerenciamento de repositórios do usuário |
| [x tea user email](#x-tea-user-email) | Listar os e-mails do usuário atual |


### x tea user info

Mostrar informações do usuário


- **Exemplo**:

Mostrar informações do usuário atual

```sh
x tea user info
```

Mostrar informações do usuário &lt;username&gt;

```sh
x tea user info <username>
```

- **Uso**:

```sh
x tea user info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | login do usuário |


### x tea user repo

Gerenciamento de repositórios do usuário


- **Exemplo**:

Listar os repositórios do usuário atual usando uma interface interativa

```sh
x tea user repo ls
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x tea user repo ls](#x-tea-user-repo-ls) | Mostrar os repositórios do usuário com uma interface interativa |
| [x tea user repo ll](#x-tea-user-repo-ll) | Listar os repositórios do usuário |
| [x tea user repo create](#x-tea-user-repo-create) | Criar um repositório para o usuário atual |


### x tea user repo ls

Mostrar os repositórios do usuário com uma interface interativa


- **Uso**:

```sh
x tea user repo ls
```

### x tea user repo ll

Listar os repositórios do usuário


- **Uso**:

```sh
x tea user repo ll
```

### x tea user repo create

Criar um repositório para o usuário atual


- **Uso**:

```sh
x tea user repo create <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do repositório |


### x tea user email

Listar os e-mails do usuário atual


- **Uso**:

```sh
x tea user email
```