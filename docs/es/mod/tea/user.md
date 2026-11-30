---
url: /es/mod/tea/user.md
---
# x tea user

gestión de usuarios

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x tea user info](#x-tea-user-info) | Mostrar información del usuario |
| [x tea user repo](#x-tea-user-repo) | Gestión de repositorios del usuario |
| [x tea user email](#x-tea-user-email) | Listar los correos electrónicos del usuario actual |


### x tea user info

Mostrar información del usuario


- **Ejemplos**:

Mostrar información del usuario actual

```sh
x tea user info
```

Mostrar la información del usuario &lt;username&gt;

```sh
x tea user info <username>
```

- **Uso**:

```sh
x tea user info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | inicio de sesión del usuario |


### x tea user repo

Gestión de repositorios del usuario


- **Ejemplos**:

Listar los repositorios del usuario actual mediante una interfaz interactiva

```sh
x tea user repo ls
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x tea user repo ls](#x-tea-user-repo-ls) | Mostrar los repositorios del usuario con una interfaz interactiva |
| [x tea user repo ll](#x-tea-user-repo-ll) | Listar los repositorios del usuario |
| [x tea user repo create](#x-tea-user-repo-create) | Crear un repositorio para el usuario actual |


### x tea user repo ls

Mostrar los repositorios del usuario con una interfaz interactiva


- **Uso**:

```sh
x tea user repo ls
```

### x tea user repo ll

Listar los repositorios del usuario


- **Uso**:

```sh
x tea user repo ll
```

### x tea user repo create

Crear un repositorio para el usuario actual


- **Uso**:

```sh
x tea user repo create <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del repositorio |


### x tea user email

Listar los correos electrónicos del usuario actual


- **Uso**:

```sh
x tea user email
```