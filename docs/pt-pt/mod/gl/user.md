---
url: /pt-pt/mod/gl/user.md
---
# x gl user

Gerenciamento de usuários

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gl user info](#x-gl-user-info) | Mostrar informações do usuário |
| [x gl user email](#x-gl-user-email) | Obter o e-mail do utilizador atual |
| [x gl user ssh](#x-gl-user-ssh) | Gerenciamento de chaves SSH do usuário |
| [x gl user gpg](#x-gl-user-gpg) | Gerenciamento de chaves GPG do usuário |
| [x gl user repo](#x-gl-user-repo) | Gerenciamento de repositórios do usuário |


### x gl user info

Mostrar informações do usuário


- **Utilização**:

```sh
x gl user info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | &lt;user_login_path&gt; ou .id=&lt;user_id&gt; (vazio é o utilizador atual) |


### x gl user email

Obter o e-mail do utilizador atual


- **Utilização**:

```sh
x gl user email
```

### x gl user ssh

Gerenciamento de chaves SSH do usuário


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x gl user ssh ls](#x-gl-user-ssh-ls) | Listar as chaves SSH públicas do usuário |
| [x gl user ssh info](#x-gl-user-ssh-info) | Exibir informações de uma chave SSH pública |
| [x gl user ssh create](#x-gl-user-ssh-create) | Criar uma chave SSH pública para o usuário |
| [x gl user ssh rm](#x-gl-user-ssh-rm) | Remover uma chave SSH pública do usuário |


### x gl user ssh ls

Listar as chaves SSH públicas do usuário


- **Utilização**:

```sh
x gl user ssh ls
```

### x gl user ssh info

Exibir informações de uma chave SSH pública


- **Utilização**:

```sh
x gl user ssh info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da chave SSH |


### x gl user ssh create

Criar uma chave SSH pública para o usuário


- **Utilização**:

```sh
x gl user ssh create <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | A chave SSH pública. stdin ("-") |


### x gl user ssh rm

Remover uma chave SSH pública do usuário


- **Utilização**:

```sh
x gl user ssh rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da chave SSH |


### x gl user gpg

Gerenciamento de chaves GPG do usuário


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x gl user gpg ls](#x-gl-user-gpg-ls) | Listar as chaves GPG do usuário |
| [x gl user gpg info](#x-gl-user-gpg-info) | Exibir informações de uma chave GPG |
| [x gl user gpg create](#x-gl-user-gpg-create) | Criar uma chave GPG para o usuário |
| [x gl user gpg rm](#x-gl-user-gpg-rm) | Remover uma chave GPG do usuário |


### x gl user gpg ls

Listar as chaves GPG do usuário


- **Utilização**:

```sh
x gl user gpg ls
```

### x gl user gpg info

Exibir informações de uma chave GPG


- **Utilização**:

```sh
x gl user gpg info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da chave GPG |


### x gl user gpg create

Criar uma chave GPG para o usuário


- **Utilização**:

```sh
x gl user gpg create <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | A chave GPG. stdin ("-") |


### x gl user gpg rm

Remover uma chave GPG do usuário


- **Utilização**:

```sh
x gl user gpg rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da chave GPG |


### x gl user repo

Gerenciamento de repositórios do usuário


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x gl user repo ls](#x-gl-user-repo-ls) | Listar os repositórios do usuário |


### x gl user repo ls

Listar os repositórios do usuário


- **Utilização**:

```sh
x gl user repo ls <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do utilizador (por omissão o utilizador autenticado) |
