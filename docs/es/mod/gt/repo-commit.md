---
url: /es/mod/gt/repo-commit.md
---
# x gt repo commit

gestión de commits del repositorio

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gt repo commit ls](#x-gt-repo-commit-ls) | Listar toda la información de commits del repositorio |
| [x gt repo commit info](#x-gt-repo-commit-info) | Mostrar información detallada del commit |
| [x gt repo commit diff](#x-gt-repo-commit-diff) | Mostrar la diferencia entre commits |


### x gt repo commit ls

Listar toda la información de commits del repositorio


- **Uso**:

```sh
x gt repo commit ls [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | SHA del commit base o nombre de la rama |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `-p`, `--path` &lt;filer_path&gt; | filtrar por ruta de archivo del repositorio |
| `--author` &lt;user&#124;email&gt; | filtrar por correo o nombre de usuario |
| `--page` &lt;num&gt; | página objetivo |
| `--per_page` &lt;num&gt; | cantidad de datos por página |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo commit info

Mostrar información detallada del commit


- **Uso**:

```sh
x gt repo commit info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | SHA del commit base o nombre de la rama |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo commit diff

Mostrar la diferencia entre commits


- **Uso**:

```sh
x gt repo commit diff [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--base` &lt;branch&#124;commit SHA&gt; | SHA del commit base o nombre de la rama |
| `--head` &lt;branch&#124;commit SHA&gt; | SHA del commit objetivo o nombre de la rama |
