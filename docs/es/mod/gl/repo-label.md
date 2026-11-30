---
url: /es/mod/gl/repo-label.md
---
# x gl repo label

Gestión de etiquetas del repositorio

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gl repo label ls](#x-gl-repo-label-ls) | Listar las etiquetas del repositorio |
| [x gl repo label create](#x-gl-repo-label-create) | Crear una etiqueta del repositorio |
| [x gl repo label get](#x-gl-repo-label-get) | Obtener una sola etiqueta |
| [x gl repo label rm](#x-gl-repo-label-rm) | Eliminar una etiqueta |


### x gl repo label ls

Listar las etiquetas del repositorio


- **Uso**:

```sh
x gl repo label ls [OPTIONS] [FLAGS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--with_counts` |  | Si se deben incluir los recuentos de issues y solicitudes de fusión |
| `--include_ancestor_groups` |  | Devolver la lista de etiquetas que coinciden con los criterios de búsqueda |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--search` | Palabra clave por la que filtrar las etiquetas |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gl repo label create

Crear una etiqueta del repositorio


- **Uso**:

```sh
x gl repo label create [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El nombre de una etiqueta |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--color` | El color de la etiqueta indicado en notación hexadecimal de 6 dígitos con el signo # inicial |
| `--description` | La descripción de la etiqueta |
| `--priority` | La prioridad de la etiqueta. Debe ser mayor o igual que cero, o null para quitar la prioridad |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gl repo label get

Obtener una sola etiqueta


- **Uso**:

```sh
x gl repo label get [OPTIONS] [FLAGS]
```

- **Opciones**:


| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--include_ancestor_groups` |  | Devolver la lista de etiquetas que coinciden con los criterios de búsqueda |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--label_id` | El ID o el título de una etiqueta del proyecto |
| `--json`, `-j` | Salida de datos JSON en bruto |


### x gl repo label rm

Eliminar una etiqueta


- **Uso**:

```sh
x gl repo label rm [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;owner_path&gt;/&lt;repo_path&gt; o .id=&lt;repo_id&gt; |
| `--label_id` | El ID o el título de una etiqueta del proyecto |
| `--yes`, `-y` | Ignorar el mensaje de confirmación de eliminación |
