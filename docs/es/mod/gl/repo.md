---
url: /es/mod/gl/repo.md
---
# x gl repo

Gestión de repositorios

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gl repo ls](#x-gl-repo-ls) | Listar los repositorios del propietario |
| [x gl repo export](#x-gl-repo-export) | Exportar los datos CSV del repositorio |
| [x gl repo create](#x-gl-repo-create) | Crear repositorio |
| [x gl repo edit](#x-gl-repo-edit) | Configurar el repositorio |
| [x gl repo cl](#x-gl-repo-cl) | Clonar el repositorio desde Gitlab |
| [x gl repo member](/es/mod/gl/repo-member.md) | Gestión de miembros del repositorio |
| [x gl repo release](/es/mod/gl/repo-release.md) | Gestión de versiones del repositorio |
| [x gl repo mr](/es/mod/gl/repo-mr.md) | Gestión de solicitudes de fusión del repositorio |
| [x gl repo hook](/es/mod/gl/repo-hook.md) | Gestión de hooks del repositorio |
| [x gl repo rename](#x-gl-repo-rename) | Renombrar el repositorio |
| [x gl repo apply](#x-gl-repo-apply) | Gestionar el repositorio mediante la declaración de configuración |
| [x gl repo branch](/es/mod/gl/repo-branch.md) | Gestión de ramas del repositorio |
| [x gl repo info](#x-gl-repo-info) | Mostrar información detallada del repositorio |
| [x gl repo rm](#x-gl-repo-rm) | Eliminar el repositorio |
| [x gl repo tag](/es/mod/gl/repo-tag.md) | Gestión de etiquetas del repositorio |
| [x gl repo label](/es/mod/gl/repo-label.md) | Gestión de etiquetas del repositorio |


### x gl repo ls

Listar los repositorios del propietario


- **Uso**:

```sh
x gl repo ls [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta del propietario (por defecto, el usuario actual) |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--visibility` |  | visibilidad del repositorio |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--owned` | Propiedad del usuario |
| `--page` | página de destino |
| `--per_page` | número de datos por página |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gl repo export

Exportar los datos CSV del repositorio


- **Uso**:

```sh
x gl repo export [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | ruta de usuario (por defecto, el usuario autenticado) |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--visibility` |  | visibilidad del repositorio |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--owned` | Propiedad del usuario |


### x gl repo create

Crear repositorio


- **Ejemplos**:

crear un repositorio público &lt;repo_name&gt; para el usuario actual

```sh
x gl repo create --visibility public <repo_name>
```

crear un repositorio &lt;repo_name&gt; para el grupo &lt;group_path&gt;

```sh
x gl repo create --group <group_path> <repo_name>
```

crear un repositorio &lt;repo_name&gt; para el grupo &lt;group_path&gt;

```sh
x gl repo create <group_path>/<repo_name>
```

- **Uso**:

```sh
x gl repo create [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre del repositorio |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--visibility` &lt;level&gt; |  | Ver el nivel de visibilidad del repositorio |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `-p`, `--path` &lt;path&gt; | ruta del repositorio |
| `--group`, `-g` &lt;group_path&#124;.id=group_id&gt; | Espacio de nombres del nuevo repositorio o .id=ID del espacio de nombres |
| `--default_branch` &lt;branch&gt; | Rama por defecto del proyecto |
| `--tag_list` &lt;tag1,tag2&gt; | La lista de etiquetas de un proyecto |
| `--description` &lt;str&gt; | Descripción del proyecto |
| `--ci_config_path` &lt;path&gt; | La ruta al archivo de configuración de CI |
| `--initialize_with_readme` &lt;path&gt; | Si se debe crear un repositorio Git con solo un archivo README.md |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gl repo edit

Configurar el repositorio


- **Uso**:

```sh
x gl repo edit|ed [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |


- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--visibility` |  | Ver el nivel de visibilidad del repositorio |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--tag_list` &lt;tag1,tag2&gt; | La lista de etiquetas de un repositorio |
| `--description` | Descripción breve del repositorio |
| `--default_branch` | El nombre de la rama por defecto |
| `--name` | El nombre del repositorio |
| `-p`, `--path` | Nombre de repositorio personalizado para el repositorio |
| `-ci_config_path` | La ruta al archivo de configuración de CI |
| `--yes`, `-y` | Ignorar el mensaje de confirmación de eliminación |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gl repo cl

Clonar el repositorio desde Gitlab


- **Uso**:

```sh
x gl repo cl|clone <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;ownerPath&gt;/&lt;repoPath&gt; (ownerPath por defecto: usuario actual) |
| `#2` | directorio |


### x gl repo rename

Renombrar el repositorio


- **Uso**:

```sh
x gl repo rename [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | Nuevo nombre del repositorio |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; |
| `--yes`, `-y` | Ignorar el mensaje de confirmación de renombrado |


### x gl repo apply

Gestionar el repositorio mediante la declaración de configuración


- **Uso**:

```sh
x gl repo apply
```

### x gl repo info

Mostrar información detallada del repositorio


- **Uso**:

```sh
x gl repo info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--license` | Incluir los datos de la licencia del proyecto |
| `--statistics` | Incluir las estadísticas del proyecto. Solo disponible para miembros con rol Reporter o superior |
| `--with_custom_attributes` | Incluir atributos personalizados en la respuesta. (solo administradores) |


### x gl repo rm

Eliminar el repositorio


- **Uso**:

```sh
x gl repo rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--yes`, `-y` | Ignorar el mensaje de confirmación de eliminación |
