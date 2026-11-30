---
url: /es/mod/gl/user.md
---
# x gl user

Gestión de usuarios

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gl user info](#x-gl-user-info) | Mostrar información del usuario |
| [x gl user email](#x-gl-user-email) | Obtener el correo electrónico del usuario actual |
| [x gl user ssh](#x-gl-user-ssh) | Gestión de claves SSH del usuario |
| [x gl user gpg](#x-gl-user-gpg) | Gestión de claves GPG del usuario |
| [x gl user repo](#x-gl-user-repo) | Gestión de repositorios del usuario |


### x gl user info

Mostrar información del usuario


- **Uso**:

```sh
x gl user info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;user_login_path&gt; o .id=&lt;user_id&gt; (vacío es el usuario actual) |


### x gl user email

Obtener el correo electrónico del usuario actual


- **Uso**:

```sh
x gl user email
```

### x gl user ssh

Gestión de claves SSH del usuario


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gl user ssh ls](#x-gl-user-ssh-ls) | Listar las claves SSH públicas del usuario |
| [x gl user ssh info](#x-gl-user-ssh-info) | Mostrar información de una clave SSH pública |
| [x gl user ssh create](#x-gl-user-ssh-create) | Crear una clave SSH pública para el usuario |
| [x gl user ssh rm](#x-gl-user-ssh-rm) | Eliminar una clave SSH pública del usuario |


### x gl user ssh ls

Listar las claves SSH públicas del usuario


- **Uso**:

```sh
x gl user ssh ls
```

### x gl user ssh info

Mostrar información de una clave SSH pública


- **Uso**:

```sh
x gl user ssh info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la clave SSH |


### x gl user ssh create

Crear una clave SSH pública para el usuario


- **Uso**:

```sh
x gl user ssh create <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | La clave SSH pública. stdin ("-") |


### x gl user ssh rm

Eliminar una clave SSH pública del usuario


- **Uso**:

```sh
x gl user ssh rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la clave SSH |


### x gl user gpg

Gestión de claves GPG del usuario


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gl user gpg ls](#x-gl-user-gpg-ls) | Listar las claves GPG del usuario |
| [x gl user gpg info](#x-gl-user-gpg-info) | Mostrar información de una clave GPG |
| [x gl user gpg create](#x-gl-user-gpg-create) | Crear una clave GPG para el usuario |
| [x gl user gpg rm](#x-gl-user-gpg-rm) | Eliminar una clave GPG del usuario |


### x gl user gpg ls

Listar las claves GPG del usuario


- **Uso**:

```sh
x gl user gpg ls
```

### x gl user gpg info

Mostrar información de una clave GPG


- **Uso**:

```sh
x gl user gpg info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la clave GPG |


### x gl user gpg create

Crear una clave GPG para el usuario


- **Uso**:

```sh
x gl user gpg create <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | La clave GPG. stdin ("-") |


### x gl user gpg rm

Eliminar una clave GPG del usuario


- **Uso**:

```sh
x gl user gpg rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID de la clave GPG |


### x gl user repo

Gestión de repositorios del usuario


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gl user repo ls](#x-gl-user-repo-ls) | Listar los repositorios del usuario |


### x gl user repo ls

Listar los repositorios del usuario


- **Uso**:

```sh
x gl user repo ls <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta del usuario (por defecto, el usuario autenticado) |
