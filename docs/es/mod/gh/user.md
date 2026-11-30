---
url: /es/mod/gh/user.md
---
# x gh user

gestión de usuarios

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gh user info](#x-gh-user-info) | Mostrar información del usuario |
| [x gh user email](#x-gh-user-email) | Listar los correos del usuario actual |
| [x gh user issue](#x-gh-user-issue) | Listar issues del usuario |
| [x gh user repo](#x-gh-user-repo) | Gestión de repositorios del usuario |
| [x gh user ssh](#x-gh-user-ssh) | Gestión de claves SSH públicas del usuario |
| [x gh user gpg](#x-gh-user-gpg) | Gestión de claves GPG del usuario |


### x gh user info

Mostrar información del usuario


- **Ejemplos**:

Mostrar información del usuario actual

```sh
x gh user info
```

Mostrar información del usuario &lt;username&gt;

```sh
x gh user info <username>
```

- **Uso**:

```sh
x gh user info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | inicio de sesión del usuario |


### x gh user email

Listar los correos del usuario actual


- **Uso**:

```sh
x gh user email
```

### x gh user issue

Listar issues del usuario


- **Uso**:

```sh
x gh user issue
```

### x gh user repo

Gestión de repositorios del usuario


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gh user repo ls](#x-gh-user-repo-ls) | IU interactiva para mostrar los repositorios del usuario |
| [x gh user repo ll](#x-gh-user-repo-ll) | Listar repositorios del usuario |
| [x gh user repo create](#x-gh-user-repo-create) | Crear repositorio para el usuario actual |


### x gh user repo ls

IU interactiva para mostrar los repositorios del usuario


- **Uso**:

```sh
x gh user repo ls <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | inicio de sesión del usuario |


### x gh user repo ll

Listar repositorios del usuario


- **Ejemplos**:

Listar los repositorios del usuario actual

```sh
x gh user repo ls
```

Listar los repositorios del usuario &lt;username&gt;

```sh
x gh user repo ls <username>
```

- **Uso**:

```sh
x gh user repo ll <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | inicio de sesión del usuario |


### x gh user repo create

Crear repositorio para el usuario actual


- **Uso**:

```sh
x gh user repo create <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre del repositorio |


### x gh user ssh

Gestión de claves SSH públicas del usuario


- **Ejemplos**:

Listar la clave SSH pública del usuario actual

```sh
x gh user ssh ls
```

Usar stdin para pasar la clave pública y crear una clave SSH pública

```sh
cat ~/.ssh/id_rsa.pub | x gh user ssh create -
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gh user ssh ls](#x-gh-user-ssh-ls) | Listar las claves SSH públicas del usuario |
| [x gh user ssh create](#x-gh-user-ssh-create) | Crear una clave SSH pública para el usuario |
| [x gh user ssh info](#x-gh-user-ssh-info) | Mostrar la información de una clave SSH pública |
| [x gh user ssh rm](#x-gh-user-ssh-rm) | Eliminar una clave SSH pública del usuario |


### x gh user ssh ls

Listar las claves SSH públicas del usuario


- **Uso**:

```sh
x gh user ssh ls <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Especificar nombre de usuario. El valor predeterminado es el usuario actual |


### x gh user ssh create

Crear una clave SSH pública para el usuario


- **Ejemplos**:

Crear una clave SSH pública con el título &lt;title&gt;

```sh
x gh user ssh create --title <title> "ssh-rsa ..."
```

Usar stdin para pasar la clave pública y crear una clave SSH pública

```sh
cat ~/.ssh/id_rsa.pub | x gh user ssh create -
```

- **Uso**:

```sh
x gh user ssh create <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | La clave SSH pública, stdin '-' |


### x gh user ssh info

Mostrar la información de una clave SSH pública


- **Uso**:

```sh
x gh user ssh info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El ID de la clave SSH pública (obtener con `x gh user ssh ls`) |


### x gh user ssh rm

Eliminar una clave SSH pública del usuario


- **Uso**:

```sh
x gh user ssh rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El ID de la clave SSH pública (obtener con `x gh user ssh ls`) |


### x gh user gpg

Gestión de claves GPG del usuario


- **Ejemplos**:

Listar las claves GPG del usuario actual

```sh
x gh user gpg ls
```

Usar una tubería por stdin para añadir una clave GPG al usuario actual

```sh
gpg --armor --export [user_id] | x gh user gpg create --name <key_name> -
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gh user gpg ls](#x-gh-user-gpg-ls) | Listar las claves GPG del usuario |
| [x gh user gpg create](#x-gh-user-gpg-create) | Crear una clave GPG para el usuario |
| [x gh user gpg info](#x-gh-user-gpg-info) | Mostrar la información de una clave GPG |
| [x gh user gpg rm](#x-gh-user-gpg-rm) | Eliminar una clave GPG del usuario |


### x gh user gpg ls

Listar las claves GPG del usuario


- **Uso**:

```sh
x gh user gpg ls <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Especificar nombre de usuario. El valor predeterminado es el usuario actual |


### x gh user gpg create

Crear una clave GPG para el usuario



::: tip * Acerca de la generación de una nueva clave GPG:
https://docs.github.com/es/authentication/managing-commit-signature-verification/generating-a-new-gpg-key
* Formato ASCII-armored, por ejemplo: `-----BEGIN PGP PUBLIC KEY BLOCK-----...`
:::


- **Ejemplos**:

Añadir una clave GPG al usuario actual

```sh
x gh user gpg create --name <key_name> '-----BEGIN PGP PUBLIC KEY BLOCK----- ...'
```

Usar una tubería por stdin para añadir una clave GPG al usuario actual

```sh
gpg --armor --export [user_id] | x gh user gpg create --name <key_name> -
```

- **Uso**:

```sh
x gh user gpg create <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Una clave GPG en formato ASCII-armored. stdin(-) |


### x gh user gpg info

Mostrar la información de una clave GPG


- **Uso**:

```sh
x gh user gpg info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El ID de la clave GPG (obtener con `x gh user gpg ls`) |


### x gh user gpg rm

Eliminar una clave GPG del usuario


- **Uso**:

```sh
x gh user gpg rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El ID de la clave GPG (obtener con `x gh user gpg ls`) |
