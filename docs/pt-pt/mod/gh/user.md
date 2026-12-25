---
url: /pt-pt/mod/gh/user.md
---
# x gh user

gestão de utilizadores

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x gh user info](#x-gh-user-info) | Mostrar informações do utilizador |
| [x gh user email](#x-gh-user-email) | Listar os emails do utilizador atual |
| [x gh user issue](#x-gh-user-issue) | Listar as issues do utilizador |
| [x gh user repo](#x-gh-user-repo) | Gestão de repositórios do utilizador |
| [x gh user ssh](#x-gh-user-ssh) | Gestão de chaves SSH públicas do utilizador |
| [x gh user gpg](#x-gh-user-gpg) | Gestão de chaves GPG do utilizador |


### x gh user info

Mostrar informações do utilizador


- **Exemplos**:

Mostrar as informações do utilizador atual

```sh
x gh user info
```

Mostrar as informações do utilizador &lt;username&gt;

```sh
x gh user info <username>
```

- **Utilização**:

```sh
x gh user info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | início de sessão do utilizador |


### x gh user email

Listar os emails do utilizador atual


- **Utilização**:

```sh
x gh user email
```

### x gh user issue

Listar as issues do utilizador


- **Utilização**:

```sh
x gh user issue
```

### x gh user repo

Gestão de repositórios do utilizador


- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x gh user repo ls](#x-gh-user-repo-ls) | IU interativa para mostrar os repositórios do utilizador |
| [x gh user repo ll](#x-gh-user-repo-ll) | Listar repositórios do utilizador |
| [x gh user repo create](#x-gh-user-repo-create) | Criar repositório para o utilizador atual |


### x gh user repo ls

IU interativa para mostrar os repositórios do utilizador


- **Utilização**:

```sh
x gh user repo ls <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | início de sessão do utilizador |


### x gh user repo ll

Listar repositórios do utilizador


- **Exemplos**:

Listar os repositórios do utilizador atual

```sh
x gh user repo ls
```

Listar os repositórios do utilizador &lt;username&gt;

```sh
x gh user repo ls <username>
```

- **Utilização**:

```sh
x gh user repo ll <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | início de sessão do utilizador |


### x gh user repo create

Criar repositório para o utilizador atual


- **Utilização**:

```sh
x gh user repo create <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do repositório |


### x gh user ssh

Gestão de chaves SSH públicas do utilizador


- **Exemplos**:

Listar as chaves SSH públicas do utilizador atual

```sh
x gh user ssh ls
```

Usar stdin para passar a chave pública e criar uma chave SSH pública

```sh
cat ~/.ssh/id_rsa.pub | x gh user ssh create -
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x gh user ssh ls](#x-gh-user-ssh-ls) | Listar as chaves SSH públicas do utilizador |
| [x gh user ssh create](#x-gh-user-ssh-create) | Criar uma chave SSH pública para o utilizador |
| [x gh user ssh info](#x-gh-user-ssh-info) | Mostrar as informações de uma chave SSH pública |
| [x gh user ssh rm](#x-gh-user-ssh-rm) | Remover uma chave SSH pública do utilizador |


### x gh user ssh ls

Listar as chaves SSH públicas do utilizador


- **Utilização**:

```sh
x gh user ssh ls <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Especificar o nome de utilizador. A predefinição é o utilizador atual |


### x gh user ssh create

Criar uma chave SSH pública para o utilizador


- **Exemplos**:

Criar uma chave SSH pública com o título &lt;title&gt;

```sh
x gh user ssh create --title <title> "ssh-rsa ..."
```

Usar stdin para passar a chave pública e criar uma chave SSH pública

```sh
cat ~/.ssh/id_rsa.pub | x gh user ssh create -
```

- **Utilização**:

```sh
x gh user ssh create <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | A chave SSH pública, stdin '-' |


### x gh user ssh info

Mostrar as informações de uma chave SSH pública


- **Utilização**:

```sh
x gh user ssh info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O ID da chave SSH pública (obtido com `x gh user ssh ls`) |


### x gh user ssh rm

Remover uma chave SSH pública do utilizador


- **Utilização**:

```sh
x gh user ssh rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O ID da chave SSH pública (obtido com `x gh user ssh ls`) |


### x gh user gpg

Gestão de chaves GPG do utilizador


- **Exemplos**:

Listar as chaves GPG do utilizador atual

```sh
x gh user gpg ls
```

Usar um pipeline por stdin para adicionar uma chave GPG ao utilizador atual

```sh
gpg --armor --export [user_id] | x gh user gpg create --name <key_name> -
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x gh user gpg ls](#x-gh-user-gpg-ls) | Listar as chaves GPG do utilizador |
| [x gh user gpg create](#x-gh-user-gpg-create) | Criar uma chave GPG para o utilizador |
| [x gh user gpg info](#x-gh-user-gpg-info) | Mostrar as informações de uma chave GPG |
| [x gh user gpg rm](#x-gh-user-gpg-rm) | Remover uma chave GPG do utilizador |


### x gh user gpg ls

Listar as chaves GPG do utilizador


- **Utilização**:

```sh
x gh user gpg ls <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Especificar o nome de utilizador. A predefinição é o utilizador atual |


### x gh user gpg create

Criar uma chave GPG para o utilizador



::: tip * Sobre a geração de uma nova chave GPG:
https://docs.github.com/pt/authentication/managing-commit-signature-verification/generating-a-new-gpg-key
* Formato ASCII-armored, por exemplo: `-----BEGIN PGP PUBLIC KEY BLOCK-----...`
:::


- **Exemplos**:

Adicionar uma chave GPG ao utilizador atual

```sh
x gh user gpg create --name <key_name> '-----BEGIN PGP PUBLIC KEY BLOCK----- ...'
```

Usar um pipeline por stdin para adicionar uma chave GPG ao utilizador atual

```sh
gpg --armor --export [user_id] | x gh user gpg create --name <key_name> -
```

- **Utilização**:

```sh
x gh user gpg create <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Uma chave GPG em formato ASCII-armored. stdin(-) |


### x gh user gpg info

Mostrar as informações de uma chave GPG


- **Utilização**:

```sh
x gh user gpg info <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O ID da chave GPG (obtido com `x gh user gpg ls`) |


### x gh user gpg rm

Remover uma chave GPG do utilizador


- **Utilização**:

```sh
x gh user gpg rm <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O ID da chave GPG (obtido com `x gh user gpg ls`) |
