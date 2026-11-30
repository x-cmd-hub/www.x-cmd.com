---
url: /es/mod/tea.md
---
# x tea

Gestionar el trabajo de gitea desde la línea de comandos


::: tip Obtener el token de acceso de gitea: https://gitea.com/user/settings/applications
- En el entorno interactivo puede usar `x tea init` para inicializar la configuración. La configuración se guardará localmente.
- También puede ejecutar el comando `x tea --cfg token=<token>` para agregar un token de acceso.
:::


## Uso

```sh
x tea [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  | Ruta del archivo de configuración usado por la orden actual |
| `--profile` &lt;name&gt; |  | Nombre del perfil de configuración usado por la orden actual |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--cur` | gestión de valores predeterminados de la sesión actual |
| `--cfg` | gestionar la configuración de tea |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x tea ddgo](/es/mod/tea/ddgo.md) | Buscar información relacionada con gitea.com en Duckduckgo con palabras clave |
| [x tea repo](/es/mod/tea/repo.md) | gestión de repositorios |
| [x tea issue](/es/mod/tea/issue.md) | gestión de incidencias del repositorio |
| [x tea user](/es/mod/tea/user.md) | gestión de usuarios |
| [x tea org](/es/mod/tea/org.md) | gestión de organizaciones |
| [x tea team](/es/mod/tea/team.md) | gestión de equipos |
| [x tea notification](/es/mod/tea/notification.md) | gestión de notificaciones |
| [x tea avatar](/es/mod/tea/avatar.md) | gestión de la libreta de direcciones de usuarios |
| [x tea init](/es/mod/tea/init.md) | Inicializar la configuración en modo interactivo |
| [x tea cl](/es/mod/tea/cl.md) | abreviatura de `x tea repo clone` |
