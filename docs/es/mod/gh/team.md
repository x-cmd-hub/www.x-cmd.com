---
url: /es/mod/gh/team.md
---
# x gh team

gestión de equipos

## Ejemplos

Listar los equipos del usuario actual

```sh
x gh team ls
```

Listar los equipos de la organización &lt;org_path&gt;

```sh
x gh team ls --org <org_path>
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gh team ls](#x-gh-team-ls) | Listar los equipos del usuario actual o de la organización |
| [x gh team info](#x-gh-team-info) | Obtener información del equipo por nombre |
| [x gh team create](#x-gh-team-create) | Crear un equipo |
| [x gh team edit](#x-gh-team-edit) | Editar un equipo |
| [x gh team rm](#x-gh-team-rm) | Eliminar un equipo |
| [x gh team child](#x-gh-team-child) | Listar los equipos secundarios del equipo especificado |
| [x gh team repo](#x-gh-team-repo) | Gestión de repositorios del equipo de la organización |


### x gh team ls

Listar los equipos del usuario actual o de la organización


- **Ejemplos**:

Listar los equipos del usuario actual

```sh
x gh team ls
```

Listar los equipos de la organización &lt;org_path&gt;

```sh
x gh team ls --org <org_path>
```

- **Uso**:

```sh
x gh team ls
```

### x gh team info

Obtener información del equipo por nombre


- **Uso**:

```sh
x gh team info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Slug del equipo |


### x gh team create

Crear un equipo


- **Uso**:

```sh
x gh team create <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del equipo |


### x gh team edit

Editar un equipo


- **Uso**:

```sh
x gh team edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Slug del equipo a editar |


### x gh team rm

Eliminar un equipo


- **Uso**:

```sh
x gh team rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Slug del equipo |


### x gh team child

Listar los equipos secundarios del equipo especificado


- **Uso**:

```sh
x gh team child <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Slug del equipo |


### x gh team repo

Gestión de repositorios del equipo de la organización


- **Ejemplos**:

Listar los repositorios de un equipo visibles para el usuario autenticado

```sh
x gh team repo ls --org <org_path> --team <team_slug>
```

Añadir los repositorios existentes &lt;repo_1&gt; &lt;repo_2&gt; al equipo

```sh
x gh team repo add --org <org_path> --team <team_slug> <repo_1> <repo_2>
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gh team repo ls](#x-gh-team-repo-ls) | Listar los repositorios de un equipo visibles para el usuario autenticado |
| [x gh team repo check](#x-gh-team-repo-check) | Comprobar si el equipo tiene permiso para el repositorio |
| [x gh team repo add](#x-gh-team-repo-add) | Añadir un repositorio existente al equipo |
| [x gh team repo edit](#x-gh-team-repo-edit) | Actualizar los permisos del equipo en el repositorio |
| [x gh team repo rm](#x-gh-team-repo-rm) | Eliminar un repositorio del equipo de la organización |


### x gh team repo ls

Listar los repositorios de un equipo visibles para el usuario autenticado


- **Uso**:

```sh
x gh team repo ls
```

### x gh team repo check

Comprobar si el equipo tiene permiso para el repositorio


- **Uso**:

```sh
x gh team repo check <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | 'Nombre del repositorio' |


### x gh team repo add

Añadir un repositorio existente al equipo


- **Ejemplos**:

Añadir los repositorios existentes &lt;repo_1&gt; &lt;repo_2&gt; al equipo

```sh
x gh team repo add --org <org_path> --team <team_slug> <repo_1> <repo_2>
```

- **Uso**:

```sh
x gh team repo add <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | 'Nombre del repositorio' |


### x gh team repo edit

Actualizar los permisos del equipo en el repositorio


- **Uso**:

```sh
x gh team repo edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | 'Nombre del repositorio' |


### x gh team repo rm

Eliminar un repositorio del equipo de la organización


- **Uso**:

```sh
x gh team repo rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | 'Nombre del repositorio' |
