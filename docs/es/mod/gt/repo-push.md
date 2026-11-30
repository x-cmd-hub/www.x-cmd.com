---
url: /es/mod/gt/repo-push.md
---
# x gt repo push

gestión de reglas de push del repositorio

## Ejemplos

Configurar y activar la regla de push que solo permite el sufijo de correo '@x-cmd.com'

```sh
x gt repo push set --repo <owner/repo> --restrict_author_email_suffix --author_email_suffix "@x-cmd.com"
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gt repo push set](#x-gt-repo-push-set) | Configurar la regla de push del repositorio |
| [x gt repo push info](#x-gt-repo-push-info) | Obtener información de la regla de push del repositorio |


### x gt repo push set

Configurar la regla de push del repositorio


- **Ejemplos**:

Configurar y activar la regla de push que solo permite el sufijo de correo '@x-cmd.com'

```sh
x gt repo push set --repo <owner/repo> --restrict_author_email_suffix --author_email_suffix "@x-cmd.com"
```

- **Uso**:

```sh
x gt repo push set [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--author_email_suffix` &lt;email_suffix&gt; | Establecer el sufijo de correo del push |
| `--commit_message_regex` &lt;regex&gt; | Establecer la expresión regular del mensaje de commit |
| `--max_file_size` &lt;size&gt; | Limitar el tamaño de un solo archivo (MB, &lt;=100MB) |
| `--restrict_push_own_commit` | Solo hacer push de tus propios commits con el correo del propietario |
| `--restrict_author_email_suffix` | Activar el push solo con el sufijo de correo indicado |
| `--restrict_commit_message` | Activar la comprobación de expresiones regulares del mensaje de commit |
| `--restrict_file_size` | Activar la comprobación del tamaño de un solo archivo |
| `--except_manager` | Activar que los administradores del repositorio ignoren todas las comprobaciones |
| `--json`, `-j` | salida de datos JSON en bruto |


### x gt repo push info

Obtener información de la regla de push del repositorio


- **Uso**:

```sh
x gt repo push info [FLAGS]
```

- **Indicadores**:


| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--repo`, `-r` &lt;owner/repo&gt; | &lt;ruta_propietario&gt;/&lt;ruta_repositorio&gt; |
| `--json`, `-j` | salida de datos JSON en bruto |
