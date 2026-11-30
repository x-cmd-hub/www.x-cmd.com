---
url: /es/mod/gl/repo-branch.md
---
# x gl repo branch

Gestión de ramas del repositorio

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gl repo branch ls](#x-gl-repo-branch-ls) | Listar las ramas del repositorio |
| [x gl repo branch info](#x-gl-repo-branch-info) | Obtener información de la rama del repositorio |
| [x gl repo branch rm](#x-gl-repo-branch-rm) | Eliminar una rama del repositorio |
| [x gl repo branch default](#x-gl-repo-branch-default) | Establecer la rama por defecto |
| [x gl repo branch protection](#x-gl-repo-branch-protection) | Gestión de ramas protegidas |


### x gl repo branch ls

Listar las ramas del repositorio


- **Uso**:

```sh
x gl repo branch ls [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--search` &lt;owner/repo&gt; | Devolver la lista de ramas que contienen la cadena de búsqueda |
| `--page` | página de destino |
| `--per_page` | número de datos por página |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gl repo branch info

Obtener información de la rama del repositorio


- **Uso**:

```sh
x gl repo branch info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de rama |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gl repo branch rm

Eliminar una rama del repositorio


- **Uso**:

```sh
x gl repo branch rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de rama |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--merged` | Eliminar todas las ramas que se hayan fusionado en la rama por defecto del repositorio |


### x gl repo branch default

Establecer la rama por defecto


- **Uso**:

```sh
x gl repo branch default [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de rama |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gl repo branch protection

Gestión de ramas protegidas


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gl repo branch protection info](#x-gl-repo-branch-protection-info) | Información de la rama protegida |
| [x gl repo branch protection ls](#x-gl-repo-branch-protection-ls) | Lista de ramas protegidas |
| [x gl repo branch protection unset](#x-gl-repo-branch-protection-unset) | Eliminar la protección de la rama |
| [x gl repo branch protection set](#x-gl-repo-branch-protection-set) | Establecer la rama como rama protegida |


### x gl repo branch protection info

Información de la rama protegida


- **Uso**:

```sh
x gl repo branch protection info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de rama |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gl repo branch protection ls

Lista de ramas protegidas


- **Uso**:

```sh
x gl repo branch protection ls [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--search` | Nombre o parte del nombre de las ramas protegidas que se buscarán |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gl repo branch protection unset

Eliminar la protección de la rama


- **Uso**:

```sh
x gl repo branch protection unset [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de rama |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |


### x gl repo branch protection set

Establecer la rama como rama protegida


- **Uso**:

```sh
x gl repo branch protection set [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de rama |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--push_access_level` | Niveles de acceso permitidos para hacer push (por defecto: 40) |
| `--merge_access_level` | Niveles de acceso permitidos para fusionar (por defecto: 40) |
| `--unprotect_access_level` | Niveles de acceso permitidos para quitar la protección (por defecto: 40) |
| `--allow_force_push` | Permitir a todos los usuarios con acceso de push hacer force push |
| `--json`, `-j` | Salida de datos JSON en bruto |
