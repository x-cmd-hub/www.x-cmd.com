---
url: /es/mod/gt/repo-tag.md
---
# x gt repo tag

gestión de etiquetas del repositorio

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gt repo tag ls](#x-gt-repo-tag-ls) | Listar etiquetas del repositorio |
| [x gt repo tag create](#x-gt-repo-tag-create) | Crear etiqueta del repositorio |


### x gt repo tag ls

Listar etiquetas del repositorio


- **Uso**:

```sh
x gt repo tag ls [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--json`, `-j` | salida de datos JSON en bruto |
| `--csv` | salida de datos csv |
| `--yml` | salida de datos yml |


### x gt repo tag create

Crear etiqueta del repositorio


- **Uso**:

```sh
x gt repo tag create [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la etiqueta a crear |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--refs` &lt;branch_name&gt; | nombre de la rama de partida |
| `--message` &lt;tag_msg&gt; | mensaje de la etiqueta |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--json`, `-j` | salida de datos JSON en bruto |
