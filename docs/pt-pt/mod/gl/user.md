---
url: /pt-pt/mod/gl/user.md
---
# x gl user

Gestão de utilizadores

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gl user info](#x-gl-user-info) | Mostrar informações do utilizador |
| [x gl user email](#x-gl-user-email) | Obter o e-mail do utilizador atual |
| [x gl user ssh](#x-gl-user-ssh) | Gestão de chaves SSH do utilizador |
| [x gl user gpg](#x-gl-user-gpg) | Gestão de chaves GPG do utilizador |
| [x gl user repo](#x-gl-user-repo) | Gestão de repositórios do utilizador |


### x gl user info

Mostrar informações do utilizador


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

Gestão de chaves SSH do utilizador


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x gl user ssh ls](#x-gl-user-ssh-ls) | Listar as chaves SSH públicas do utilizador |
| [x gl user ssh info](#x-gl-user-ssh-info) | Mostrar informações de uma chave SSH pública |
| [x gl user ssh create](#x-gl-user-ssh-create) | Criar uma chave SSH pública para o utilizador |
| [x gl user ssh rm](#x-gl-user-ssh-rm) | Remover uma chave SSH pública do utilizador |


### x gl user ssh ls

Listar as chaves SSH públicas do utilizador


- **Utilização**:

```sh
x gl user ssh ls
```

### x gl user ssh info

Mostrar informações de uma chave SSH pública


- **Utilização**:

```sh
x gl user ssh info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da chave SSH |


### x gl user ssh create

Criar uma chave SSH pública para o utilizador


- **Utilização**:

```sh
x gl user ssh create <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | A chave SSH pública. stdin ("-") |


### x gl user ssh rm

Remover uma chave SSH pública do utilizador


- **Utilização**:

```sh
x gl user ssh rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da chave SSH |


### x gl user gpg

Gestão de chaves GPG do utilizador


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x gl user gpg ls](#x-gl-user-gpg-ls) | Listar as chaves GPG do utilizador |
| [x gl user gpg info](#x-gl-user-gpg-info) | Mostrar informações de uma chave GPG |
| [x gl user gpg create](#x-gl-user-gpg-create) | Criar uma chave GPG para o utilizador |
| [x gl user gpg rm](#x-gl-user-gpg-rm) | Remover uma chave GPG do utilizador |


### x gl user gpg ls

Listar as chaves GPG do utilizador


- **Utilização**:

```sh
x gl user gpg ls
```

### x gl user gpg info

Mostrar informações de uma chave GPG


- **Utilização**:

```sh
x gl user gpg info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da chave GPG |


### x gl user gpg create

Criar uma chave GPG para o utilizador


- **Utilização**:

```sh
x gl user gpg create <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | A chave GPG. stdin ("-") |


### x gl user gpg rm

Remover uma chave GPG do utilizador


- **Utilização**:

```sh
x gl user gpg rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da chave GPG |


### x gl user repo

Gestão de repositórios do utilizador


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x gl user repo ls](#x-gl-user-repo-ls) | Listar os repositórios do utilizador |


### x gl user repo ls

Listar os repositórios do utilizador


- **Utilização**:

```sh
x gl user repo ls <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do utilizador (por omissão o utilizador autenticado) |
