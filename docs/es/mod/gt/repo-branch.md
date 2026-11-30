---
url: /es/mod/gt/repo-branch.md
---
# x gt repo branch

gestión de ramas del repositorio

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gt repo branch ls](#x-gt-repo-branch-ls) | Listar las ramas del repositorio |
| [x gt repo branch info](#x-gt-repo-branch-info) | Mostrar información detallada de la rama |
| [x gt repo branch create](#x-gt-repo-branch-create) | Crear rama del repositorio |
| [x gt repo branch default](#x-gt-repo-branch-default) | Establecer la rama por defecto del repositorio |
| [x gt repo branch protection](#x-gt-repo-branch-protection) | gestión de ramas protegidas del repositorio |


### x gt repo branch ls

Listar las ramas del repositorio


- **Uso**:

```sh
x gt repo branch ls [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--page` &lt;num&gt; | página objetivo |
| `--per_page` &lt;num&gt; | cantidad de datos por página |
| `--json`, `-j` | salida de datos JSON en bruto |
| `--csv` | salida de datos csv |
| `--yml` | salida de datos yml |


### x gt repo branch info

Mostrar información detallada de la rama


- **Uso**:

```sh
x gt repo branch info [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la rama |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo branch create

Crear rama del repositorio


- **Uso**:

```sh
x gt repo branch create [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la rama |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--refs` &lt;branch&gt; | nombre de la rama inicial |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo branch default

Establecer la rama por defecto del repositorio


- **Uso**:

```sh
x gt repo branch default [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la rama |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo branch protection

gestión de ramas protegidas del repositorio


- **Subcomandos**:


| Nombre | Descripción |
| ------- | ------- |
| [x gt repo branch protection set](#x-gt-repo-branch-protection-set) | Establecer la estrategia de ramas protegidas del repositorio |
| [x gt repo branch protection edit](#x-gt-repo-branch-protection-edit) | Editar la estrategia de ramas protegidas del repositorio |
| [x gt repo branch protection unset](#x-gt-repo-branch-protection-unset) | Eliminar la estrategia de ramas protegidas del repositorio |


### x gt repo branch protection set

Establecer la estrategia de ramas protegidas del repositorio


- **Uso**:

```sh
x gt repo branch protection set [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la rama |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo branch protection edit

Editar la estrategia de ramas protegidas del repositorio


- **Uso**:

```sh
x gt repo branch protection edit|ed [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la rama de destino o comodín |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--pusher` &lt;admin&#124;none&#124;username(separator ;)&gt; | lista de nombres permitidos para hacer push |
| `--merger` &lt;admin&#124;none&#124;username(separator ;)&gt; | lista de nombres permitidos para fusionar |
| `--new_wildcard` &lt;wildcard&gt; | actualizar el nuevo comodín |


### x gt repo branch protection unset

Eliminar la estrategia de ramas protegidas del repositorio


- **Uso**:

```sh
x gt repo branch protection unset [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | nombre de la rama de destino o comodín |


- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
