---
url: /es/mod/fjo/user.md
---
# x fjo user

Gestión de usuarios

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x fjo user info](#x-fjo-user-info) | Mostrar información del usuario |
| [x fjo user repo](#x-fjo-user-repo) | Gestión de repositorios del usuario |
| [x fjo user email](#x-fjo-user-email) | Listar los correos del usuario actual |


### x fjo user info

Mostrar información del usuario


- **Ejemplos**:

Mostrar información del usuario actual

```sh
x fjo user info
```

Mostrar la información del usuario &lt;username&gt;

```sh
x fjo user info <username>
```

- **Uso**:

```sh
x fjo user info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | inicio de sesión del usuario |


### x fjo user repo

Gestión de repositorios del usuario


- **Ejemplos**:

Listar los repositorios del usuario actual con una UI interactiva

```sh
x fjo user repo ls
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x fjo user repo ls](#x-fjo-user-repo-ls) | UI interactiva para mostrar los repositorios del usuario |
| [x fjo user repo ll](#x-fjo-user-repo-ll) | Listar los repositorios del usuario |
| [x fjo user repo create](#x-fjo-user-repo-create) | Crear un repositorio para el usuario actual |


### x fjo user repo ls

UI interactiva para mostrar los repositorios del usuario


- **Uso**:

```sh
x fjo user repo ls
```

### x fjo user repo ll

Listar los repositorios del usuario


- **Uso**:

```sh
x fjo user repo ll
```

### x fjo user repo create

Crear un repositorio para el usuario actual


- **Uso**:

```sh
x fjo user repo create <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del repositorio |


### x fjo user email

Listar los correos del usuario actual


- **Uso**:

```sh
x fjo user email
```