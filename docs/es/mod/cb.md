---
url: /es/mod/cb.md
---
# x cb

Tu compañero de línea de comandos para Codeberg.


::: tip Obtener el token de acceso de Codeberg: https://codeberg.org/user/settings/applications
- En el entorno interactivo use `x cb init` para inicializar la configuración. La configuración se guardará localmente.
- Ejecute el comando `x cb --cfg token=<token>` para añadir un token de acceso.
:::


## Uso

```sh
x cb [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  | La ruta del archivo de configuración utilizado por el comando actual |
| `--profile` &lt;name&gt; |  | El nombre del perfil de configuración utilizado por el comando actual |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--cur` | Gestión de valores predeterminados de la sesión actual |
| `--cfg` | Gestionar la configuración de cb |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x cb ddgo](/es/mod/cb/ddgo.md) | Buscar en Duckduckgo información relacionada con codeberg.org mediante palabras clave |
| [x cb repo](/es/mod/cb/repo.md) | Gestión de repositorios |
| [x cb issue](/es/mod/cb/issue.md) | Gestión de incidencias del repositorio |
| [x cb user](/es/mod/cb/user.md) | Gestión de usuarios |
| [x cb org](/es/mod/cb/org.md) | Gestión de organizaciones |
| [x cb team](/es/mod/cb/team.md) | Gestión de equipos |
| [x cb notification](/es/mod/cb/notification.md) | Gestión de notificaciones |
| [x cb codeurl](/es/mod/cb/codeurl.md) | Obtener la URL de origen de Codeberg |
| [x cb avatar](/es/mod/cb/avatar.md) | Gestión de la libreta de direcciones de usuarios |
| [x cb init](/es/mod/cb/init.md) | Inicializar la configuración en modo interactivo |
| [x cb cl](/es/mod/cb/cl.md) | abreviatura de `x cb repo clone` |
| [x cb pr](/es/mod/cb/pr.md) | Gestión de pull requests del repositorio |
