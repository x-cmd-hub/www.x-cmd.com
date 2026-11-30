---
url: /es/mod/fjo/org.md
---
# x fjo org

Gestión de organizaciones

## Ejemplos

Listar todas las organizaciones del usuario

```sh
x fjo org ls
```

Listar todos los miembros de la organización con una UI interactiva

```sh
x fjo org membership ls --org x-cmd
```

Crear el repositorio &lt;repo_name&gt; en la organización &lt;org_path&gt;

```sh
x fjo org repo create <org_path>/<repo_name>
```

Listar todos los repositorios de una organización con una UI interactiva

```sh
x fjo org repo ls x-cmd
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x fjo org ls](#x-fjo-org-ls) | Listar todas las organizaciones |
| [x fjo org info](#x-fjo-org-info) | Mostrar información de la organización |
| [x fjo org member](#x-fjo-org-member) | gestión de membresías de la organización |
| [x fjo org repo](#x-fjo-org-repo) | gestión de repositorios de la organización |


### x fjo org ls

Listar todas las organizaciones


- **Ejemplos**:

Listar todas las organizaciones del usuario

```sh
x fjo org ls
```

Listar todas las organizaciones del usuario &lt;user&gt;

```sh
x fjo org ls --user <user>
```

- **Uso**:

```sh
x fjo org ls
```

### x fjo org info

Mostrar información de la organización


- **Ejemplos**:

Listar los detalles de la organización x-cmd

```sh
x fjo org info x-cmd
```

- **Uso**:

```sh
x fjo org info <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de la organización |


### x fjo org member

gestión de membresías de la organización


- **Ejemplos**:

Listar todos los miembros de la organización con una UI interactiva

```sh
x fjo org membership ls --org x-cmd
```

Eliminar al miembro &lt;user&gt; de la organización &lt;org&gt;

```sh
x fjo org membership rm --org <org> <user>
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x fjo org member ls](#x-fjo-org-member-ls) | Mostrar la membresía de la organización con una UI interactiva |
| [x fjo org member ll](#x-fjo-org-member-ll) | Listar los miembros de la organización |
| [x fjo org member rm](#x-fjo-org-member-rm) | Eliminar la membresía de la organización |


### x fjo org member ls

Mostrar la membresía de la organización con una UI interactiva


- **Ejemplos**:

Listar todos los miembros de la organización x-cmd usando una UI interactiva

```sh
x fjo org membership ls --org x-cmd
```

- **Uso**:

```sh
x fjo org member|membership ls
```

### x fjo org member ll

Listar los miembros de la organización


- **Ejemplos**:

Listar todos los miembros de la organización x-cmd usando una tabla de terminal

```sh
x fjo org membership ll --org x-cmd
```

- **Uso**:

```sh
x fjo org member|membership ll
```

### x fjo org member rm

Eliminar la membresía de la organización


- **Ejemplos**:

Eliminar al miembro &lt;user&gt; de la organización &lt;org&gt;

```sh
x fjo org membership rm --org <org> <user>
```

- **Uso**:

```sh
x fjo org member|membership rm <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Ruta de inicio de sesión del usuario |


### x fjo org repo

gestión de repositorios de la organización


- **Ejemplos**:

Crear el repositorio &lt;repo_name&gt; en la organización &lt;org_path&gt;

```sh
x fjo org repo create <org_path>/<repo_name>
```

Cambiar el repositorio x-cmd a un repositorio privado

```sh
x fjo org repo edit --access private x-cmd/x-cmd
```

- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x fjo org repo ls](#x-fjo-org-repo-ls) | Mostrar los repositorios de la organización con una UI interactiva |
| [x fjo org repo ll](#x-fjo-org-repo-ll) | Listar los repositorios de la organización |
| [x fjo org repo create](#x-fjo-org-repo-create) | Crear un repositorio de organización |
| [x fjo org repo edit](#x-fjo-org-repo-edit) | Editar la configuración del repositorio de la organización |


### x fjo org repo ls

Mostrar los repositorios de la organización con una UI interactiva


- **Ejemplos**:

Listar todos los repositorios de una organización con una UI interactiva

```sh
x fjo org repo ls x-cmd
```

- **Uso**:

```sh
x fjo org repo ls <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de la organización |


### x fjo org repo ll

Listar los repositorios de la organización


- **Ejemplos**:

Listar todos los repositorios de una organización con una tabla

```sh
x fjo org repo ll x-cmd
```

- **Uso**:

```sh
x fjo org repo ll <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de la organización |


### x fjo org repo create

Crear un repositorio de organización


- **Ejemplos**:

Crear el repositorio &lt;repo_name&gt; en la organización &lt;org_path&gt;

```sh
x fjo org repo create <org_path>/<repo_name>
```

Crear el repositorio &lt;repo_name&gt; en la organización &lt;org_path&gt;

```sh
x fjo org repo create --org <org_path> <repo_name>
```

- **Uso**:

```sh
x fjo org repo create <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nombre del repositorio |


### x fjo org repo edit

Editar la configuración del repositorio de la organización


- **Ejemplos**:

Cambiar el repositorio x-cmd a un repositorio privado

```sh
x fjo org repo edit --access private x-cmd/x-cmd
```

Cambiar el nombre del repositorio "x-cmd" a "myrepo"

```sh
x fjo org repo edit --name myrepo x-cmd/x-cmd
```

- **Uso**:

```sh
x fjo org repo edit|ed <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
