---
url: /es/mod/gl.md
---
# x gl

Gestionar el trabajo de GitLab desde la línea de comandos


::: tip Obtener el token de acceso de GitLab: https://gitlab.com/-/profile/personal_access_tokens
- En modo interactivo, usar `x gl --init` para inicializar la configuración. La configuración se guarda localmente.
- Ejecutar el comando `x gl --cfg token=<token>` para añadir un token de acceso.
:::


## Uso

```sh
x gl [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  | La ruta del archivo de configuración utilizado por la orden actual |
| `--profile` &lt;name&gt; |  | El nombre del perfil de configuración utilizado por la orden actual |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--cur` | Gestión de valores predeterminados de la sesión actual |
| `--cfg` | Gestionar la configuración de gl |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gl repo](/es/mod/gl/repo.md) | Gestión de repositorios |
| [x gl issue](/es/mod/gl/issue.md) | Gestión de incidencias |
| [x gl user](/es/mod/gl/user.md) | Gestión de usuarios |
| [x gl group](/es/mod/gl/group.md) | Gestión de grupos |
| [x gl deploy](/es/mod/gl/deploy.md) | Gestión de despliegues |
| [x gl snippet](/es/mod/gl/snippet.md) | Gestión de fragmentos de código |
| [x gl subgroup](/es/mod/gl/subgroup.md) | Gestión de subgrupos |
| [x gl avatar](/es/mod/gl/avatar.md) | Gestión de la libreta de direcciones de usuarios |
| [x gl codeurl](/es/mod/gl/codeurl.md) | Obtener la URL de origen de GitLab |
| [x gl init](/es/mod/gl/init.md) | Inicializar la configuración en modo interactivo |
| [x gl cl](/es/mod/gl/cl.md) | abreviatura de `x gl repo clone` |
| [x gl ddgo](/es/mod/gl/ddgo.md) | Buscar información relacionada con GitLab usando DuckDuckGo |
| [x gl mr](/es/mod/gl/mr.md) | abreviatura de `x gl repo mr` |
