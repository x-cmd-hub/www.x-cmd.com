---
url: /es/mod/tea/org.md
---
# x tea org

gestión de organizaciones

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x tea org ls](#x-tea-org-ls) | Listar todas las organizaciones |
| [x tea org info](#x-tea-org-info) | Mostrar información detallada de la organización |
| [x tea org member](#x-tea-org-member) | Gestionar la pertenencia a organizaciones |
| [x tea org repo](#x-tea-org-repo) | Listar todos los repositorios |


### x tea org ls

Listar todas las organizaciones


- **Uso**:

```sh
x tea org ls
```

### x tea org info

Mostrar información detallada de la organización


- **Ejemplos**:

Listar los detalles de la organización x-cmd

```sh
x tea org info x-cmd
```

- **Uso**:

```sh
x tea org info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de la organización |


### x tea org member

Gestionar la pertenencia a organizaciones


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x tea org member ls](#x-tea-org-member-ls) | Mostrar la pertenencia a la organización con una UI interactiva |
| [x tea org member ll](#x-tea-org-member-ll) | Listar los miembros de la organización |
| [x tea org member rm](#x-tea-org-member-rm) | Eliminar la pertenencia a la organización |


### x tea org member ls

Mostrar la pertenencia a la organización con una UI interactiva


- **Ejemplos**:

Listar todos los miembros de la organización con una UI interactiva

```sh
x tea org membership ls --org mnnnx
```

- **Uso**:

```sh
x tea org member|membership ls
```

### x tea org member ll

Listar los miembros de la organización


- **Ejemplos**:

Listar todos los miembros de la organización con una tabla de terminal

```sh
x tea org membership ll --org mnnnx
```

- **Uso**:

```sh
x tea org member|membership ll
```

### x tea org member rm

Eliminar la pertenencia a la organización


- **Uso**:

```sh
x tea org member|membership rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta de inicio de sesión del usuario |


### x tea org repo

Listar todos los repositorios


- **Ejemplos**:

Listar todos los repositorios privados de una organización con una UI interactiva

```sh
x tea org repo ls x-cmd
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x tea org repo ls](#x-tea-org-repo-ls) | Mostrar los repositorios de la organización con una UI interactiva |
| [x tea org repo ll](#x-tea-org-repo-ll) | Listar los repositorios de la organización |
| [x tea org repo create](#x-tea-org-repo-create) | Crear un repositorio en la organización |


### x tea org repo ls

Mostrar los repositorios de la organización con una UI interactiva


- **Uso**:

```sh
x tea org repo ls <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de la organización |


### x tea org repo ll

Listar los repositorios de la organización


- **Uso**:

```sh
x tea org repo ll <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de la organización |


### x tea org repo create

Crear un repositorio en la organización


- **Ejemplos**:

Crear el repositorio &lt;repo_name&gt; en la organización &lt;org_path&gt;

```sh
x tea org repo create <org_path>/<repo_name>
```

Crear el repositorio &lt;repo_name&gt; en la organización &lt;org_path&gt;

```sh
x tea org repo create --org <org_path> <repo_name>
```

- **Uso**:

```sh
x tea org repo create <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del repositorio |
