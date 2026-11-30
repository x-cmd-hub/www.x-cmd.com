---
url: /es/mod/fjo/team.md
---
# x fjo team

Gestión de equipos

## Ejemplos

Crear un equipo con acceso al código

```sh
x fjo team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

Listar los repositorios de un equipo

```sh
x fjo team repo ls --id <team_id>
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x fjo team ls](#x-fjo-team-ls) | Listar los equipos del usuario o de la organización actuales |
| [x fjo team info](#x-fjo-team-info) | Obtener información del equipo por nombre |
| [x fjo team create](#x-fjo-team-create) | Para crear un equipo |
| [x fjo team edit](#x-fjo-team-edit) | Para editar un equipo |
| [x fjo team rm](#x-fjo-team-rm) | Para eliminar un equipo |
| [x fjo team repo](#x-fjo-team-repo) | Gestión de repositorios de equipos de la organización |
| [x fjo team member](#x-fjo-team-member) | Gestión de miembros del equipo |


### x fjo team ls

Listar los equipos del usuario o de la organización actuales


- **Ejemplos**:

Listar los equipos del usuario actual

```sh
x fjo team ls
```

Listar los equipos de la organización &lt;org_path&gt;

```sh
x fjo team ls --org <org_path>
```

- **Uso**:

```sh
x fjo team ls
```

### x fjo team info

Obtener información del equipo por nombre


- **Uso**:

```sh
x fjo team info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del equipo |


### x fjo team create

Para crear un equipo


- **Ejemplos**:

Crear un equipo que tenga acceso al código

```sh
x fjo team create --org <org_path> --units 'repo.code' --units_map '{"repo.code": "write"}' <team_name>

```

- **Uso**:

```sh
x fjo team create [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre del equipo |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--units` &lt;units&gt; |  | Permitir el acceso a secciones del repositorio |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--org` &lt;path&gt; | ruta de la organización |
| `--description` &lt;desc&gt; | descripción del equipo |
| `--units_map` &lt;json&gt; | Permisos correspondientes a la sección del repositorio (parámetro --units) |
| `--permission` &lt;permission&gt; | Permisos de acceso del equipo |
| `--can_create_org_repo` | Los miembros pueden crear nuevos repositorios en la organización |
| `--includes_all_repositories` | El equipo tiene acceso a todos los repositorios |
| `--json`, `-j` | obtener datos JSON sin procesar |


### x fjo team edit

Para editar un equipo


- **Uso**:

```sh
x fjo team edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ID del equipo |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--units` &lt;units&gt; |  | Permitir el acceso a secciones del repositorio |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--name` &lt;name&gt; | nombre del equipo |
| `--description` &lt;desc&gt; | descripción del equipo |
| `--units_map` &lt;json&gt; | Permisos correspondientes a la sección del repositorio (parámetro --units) |
| `--permission` &lt;permission&gt; | Permisos de acceso del equipo |
| `--can_create_org_repo` | Los miembros pueden crear nuevos repositorios en la organización |
| `--includes_all_repositories` | El equipo tiene acceso a todos los repositorios |
| `--json`, `-j` | obtener datos JSON sin procesar |


### x fjo team rm

Para eliminar un equipo


- **Uso**:

```sh
x fjo team rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | slug del equipo |


### x fjo team repo

Gestión de repositorios de equipos de la organización


- **Ejemplos**:

Listar los repositorios de un equipo

```sh
x fjo team repo ls --id <team_id>
```

Añadir el repositorio existente &lt;repo&gt; al equipo

```sh
x fjo team repo add --org <org_path> --id <team_id> <repo>
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x fjo team repo ls](#x-fjo-team-repo-ls) | Listar los repositorios de un equipo |
| [x fjo team repo add](#x-fjo-team-repo-add) | Añadir un repositorio existente al equipo |
| [x fjo team repo rm](#x-fjo-team-repo-rm) | Eliminar el repositorio del equipo de la organización |


### x fjo team repo ls

Listar los repositorios de un equipo


- **Uso**:

```sh
x fjo team repo ls
```

### x fjo team repo add

Añadir un repositorio existente al equipo


- **Ejemplos**:

Añadir el repositorio existente &lt;repo&gt; al equipo

```sh
x fjo team repo add --org <org_path> --id <team_id> <repo>
```

- **Uso**:

```sh
x fjo team repo add <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del repositorio |


### x fjo team repo rm

Eliminar el repositorio del equipo de la organización


- **Uso**:

```sh
x fjo team repo rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del repositorio |


### x fjo team member

Gestión de miembros del equipo


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x fjo team member ls](#x-fjo-team-member-ls) | Mostrar los miembros de la organización con una interfaz interactiva |
| [x fjo team member add](#x-fjo-team-member-add) | Añadir un miembro del equipo |
| [x fjo team member info](#x-fjo-team-member-info) | Mostrar la información de los miembros del equipo |
| [x fjo team member rm](#x-fjo-team-member-rm) | Eliminar un miembro del equipo |


### x fjo team member ls

Mostrar los miembros de la organización con una interfaz interactiva


- **Ejemplos**:

Listar todos los miembros del equipo con una interfaz interactiva

```sh
x fjo team member ls --team x-cmd/yy
```

- **Uso**:

```sh
x fjo team member ls
```

### x fjo team member add

Añadir un miembro del equipo


- **Uso**:

```sh
x fjo team member add <#1> <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de usuario |
| `#n` |  |


### x fjo team member info

Mostrar la información de los miembros del equipo


- **Uso**:

```sh
x fjo team member info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de usuario |


### x fjo team member rm

Eliminar un miembro del equipo


- **Uso**:

```sh
x fjo team member rm <#1> <#n>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de usuario |
| `#n` |  |
