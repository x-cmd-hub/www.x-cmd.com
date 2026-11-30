---
url: /es/mod/cb/user.md
---
# x cb user

Gestión de usuarios

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x cb user info](#x-cb-user-info) | Mostrar información del usuario |
| [x cb user repo](#x-cb-user-repo) | Gestión de repositorios del usuario |
| [x cb user email](#x-cb-user-email) | Listar las direcciones de correo del usuario actual |


### x cb user info

Mostrar información del usuario


- **Ejemplos**:

Mostrar información del usuario actual

```sh
x cb user info
```

Mostrar la información del usuario &lt;username&gt;

```sh
x cb user info <username>
```

- **Uso**:

```sh
x cb user info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | inicio de sesión del usuario |


### x cb user repo

Gestión de repositorios del usuario


- **Ejemplos**:

Listar los repositorios del usuario actual mediante una interfaz interactiva

```sh
x cb user repo ls
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x cb user repo ls](#x-cb-user-repo-ls) | Interfaz interactiva para ver los repositorios del usuario |
| [x cb user repo ll](#x-cb-user-repo-ll) | Listar los repositorios del usuario |
| [x cb user repo create](#x-cb-user-repo-create) | Crear un repositorio para el usuario actual |


### x cb user repo ls

Interfaz interactiva para ver los repositorios del usuario


- **Uso**:

```sh
x cb user repo ls
```

### x cb user repo ll

Listar los repositorios del usuario


- **Uso**:

```sh
x cb user repo ll
```

### x cb user repo create

Crear un repositorio para el usuario actual


- **Uso**:

```sh
x cb user repo create <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del repositorio |


### x cb user email

Listar las direcciones de correo del usuario actual


- **Uso**:

```sh
x cb user email
```