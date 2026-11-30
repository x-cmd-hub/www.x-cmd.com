---
url: /es/mod/gl/repo-tag.md
---
# x gl repo tag

Gestión de etiquetas del repositorio

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gl repo tag ls](#x-gl-repo-tag-ls) | Listar las etiquetas del repositorio |
| [x gl repo tag info](#x-gl-repo-tag-info) | Mostrar información de la etiqueta del repositorio |
| [x gl repo tag create](#x-gl-repo-tag-create) | Crear una etiqueta del repositorio |
| [x gl repo tag rm](#x-gl-repo-tag-rm) | Eliminar una etiqueta del repositorio |


### x gl repo tag ls

Listar las etiquetas del repositorio


- **Uso**:

```sh
x gl repo tag ls [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--order_by` | Devolver las etiquetas ordenadas por nombre o por campos de actualización. Por defecto, updated |
| `--sort` | Devolver las etiquetas ordenadas de forma ascendente o descendente. Por defecto, desc |
| `--include_html_description` | Devolver la lista de etiquetas que coinciden con los criterios de búsqueda |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gl repo tag info

Mostrar información de la etiqueta del repositorio


- **Uso**:

```sh
x gl repo tag info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El nombre de la etiqueta |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gl repo tag create

Crear una etiqueta del repositorio


- **Uso**:

```sh
x gl repo tag create [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El nombre de la etiqueta |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--ref` | Crear una etiqueta usando el SHA de un commit, otro nombre de etiqueta o un nombre de rama |
| `--message` | Crea una etiqueta anotada |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gl repo tag rm

Eliminar una etiqueta del repositorio


- **Uso**:

```sh
x gl repo tag rm [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El nombre de la etiqueta |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--yes`, `-y` | Ignorar el mensaje de confirmación de eliminación |
