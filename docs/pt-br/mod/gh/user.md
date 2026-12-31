---
url: /pt-br/mod/gh/user.md
---
# x gh user

gerenciamento de usuários

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x gh user info](#x-gh-user-info) | Mostrar informações do usuário |
| [x gh user email](#x-gh-user-email) | Listar os emails do usuário atual |
| [x gh user issue](#x-gh-user-issue) | Listar as issues do usuário |
| [x gh user repo](#x-gh-user-repo) | Gerenciamento de repositórios do usuário |
| [x gh user ssh](#x-gh-user-ssh) | Gerenciamento de chaves SSH públicas do usuário |
| [x gh user gpg](#x-gh-user-gpg) | Gerenciamento de chaves GPG do usuário |


### x gh user info

Mostrar informações do usuário


- **Exemplo**:

Mostrar as informações do usuário atual

```sh
x gh user info
```

Mostrar as informações do usuário &lt;username&gt;

```sh
x gh user info <username>
```

- **Uso**:

```sh
x gh user info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | login do usuário |


### x gh user email

Listar os emails do usuário atual


- **Uso**:

```sh
x gh user email
```

### x gh user issue

Listar as issues do usuário


- **Uso**:

```sh
x gh user issue
```

### x gh user repo

Gerenciamento de repositórios do usuário


- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x gh user repo ls](#x-gh-user-repo-ls) | IU interativa para mostrar os repositórios do usuário |
| [x gh user repo ll](#x-gh-user-repo-ll) | Listar repositórios do usuário |
| [x gh user repo create](#x-gh-user-repo-create) | Criar repositório para o usuário atual |


### x gh user repo ls

IU interativa para mostrar os repositórios do usuário


- **Uso**:

```sh
x gh user repo ls <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | login do usuário |


### x gh user repo ll

Listar repositórios do usuário


- **Exemplo**:

Listar os repositórios do usuário atual

```sh
x gh user repo ls
```

Listar os repositórios do usuário &lt;username&gt;

```sh
x gh user repo ls <username>
```

- **Uso**:

```sh
x gh user repo ll <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | login do usuário |


### x gh user repo create

Criar repositório para o usuário atual


- **Uso**:

```sh
x gh user repo create <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | nome do repositório |


### x gh user ssh

Gerenciamento de chaves SSH públicas do usuário


- **Exemplo**:

Listar as chaves SSH públicas do usuário atual

```sh
x gh user ssh ls
```

Usar stdin para passar a chave pública e criar uma chave SSH pública

```sh
cat ~/.ssh/id_rsa.pub | x gh user ssh create -
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x gh user ssh ls](#x-gh-user-ssh-ls) | Listar as chaves SSH públicas do usuário |
| [x gh user ssh create](#x-gh-user-ssh-create) | Criar uma chave SSH pública para o usuário |
| [x gh user ssh info](#x-gh-user-ssh-info) | Mostrar as informações de uma chave SSH pública |
| [x gh user ssh rm](#x-gh-user-ssh-rm) | Remover uma chave SSH pública do usuário |


### x gh user ssh ls

Listar as chaves SSH públicas do usuário


- **Uso**:

```sh
x gh user ssh ls <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Especificar o nome de usuário. O padrão é o usuário atual |


### x gh user ssh create

Criar uma chave SSH pública para o usuário


- **Exemplo**:

Criar uma chave SSH pública com o título &lt;title&gt;

```sh
x gh user ssh create --title <title> "ssh-rsa ..."
```

Usar stdin para passar a chave pública e criar uma chave SSH pública

```sh
cat ~/.ssh/id_rsa.pub | x gh user ssh create -
```

- **Uso**:

```sh
x gh user ssh create <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | A chave SSH pública, stdin '-' |


### x gh user ssh info

Mostrar as informações de uma chave SSH pública


- **Uso**:

```sh
x gh user ssh info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O ID da chave SSH pública (obtido com `x gh user ssh ls`) |


### x gh user ssh rm

Remover uma chave SSH pública do usuário


- **Uso**:

```sh
x gh user ssh rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O ID da chave SSH pública (obtido com `x gh user ssh ls`) |


### x gh user gpg

Gerenciamento de chaves GPG do usuário


- **Exemplo**:

Listar as chaves GPG do usuário atual

```sh
x gh user gpg ls
```

Usar um pipeline por stdin para adicionar uma chave GPG ao usuário atual

```sh
gpg --armor --export [user_id] | x gh user gpg create --name <key_name> -
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x gh user gpg ls](#x-gh-user-gpg-ls) | Listar as chaves GPG do usuário |
| [x gh user gpg create](#x-gh-user-gpg-create) | Criar uma chave GPG para o usuário |
| [x gh user gpg info](#x-gh-user-gpg-info) | Mostrar as informações de uma chave GPG |
| [x gh user gpg rm](#x-gh-user-gpg-rm) | Remover uma chave GPG do usuário |


### x gh user gpg ls

Listar as chaves GPG do usuário


- **Uso**:

```sh
x gh user gpg ls <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Especificar o nome de usuário. O padrão é o usuário atual |


### x gh user gpg create

Criar uma chave GPG para o usuário



::: tip * Sobre a geração de uma nova chave GPG:
https://docs.github.com/pt/authentication/managing-commit-signature-verification/generating-a-new-gpg-key
* Formato ASCII-armored, por exemplo: `-----BEGIN PGP PUBLIC KEY BLOCK-----...`
:::


- **Exemplo**:

Adicionar uma chave GPG ao usuário atual

```sh
x gh user gpg create --name <key_name> '-----BEGIN PGP PUBLIC KEY BLOCK----- ...'
```

Usar um pipeline por stdin para adicionar uma chave GPG ao usuário atual

```sh
gpg --armor --export [user_id] | x gh user gpg create --name <key_name> -
```

- **Uso**:

```sh
x gh user gpg create <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Uma chave GPG em formato ASCII-armored. stdin(-) |


### x gh user gpg info

Mostrar as informações de uma chave GPG


- **Uso**:

```sh
x gh user gpg info <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O ID da chave GPG (obtido com `x gh user gpg ls`) |


### x gh user gpg rm

Remover uma chave GPG do usuário


- **Uso**:

```sh
x gh user gpg rm <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | O ID da chave GPG (obtido com `x gh user gpg ls`) |
