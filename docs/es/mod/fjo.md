---
url: /es/mod/fjo.md
---
# x fjo

Gestionar el trabajo de forgejo desde la línea de comandos


::: tip En entornos interactivos se puede usar `x fjo init` para inicializar la configuración, que se guardará localmente
También puedes ejecutar el comando `x fjo --cfg token=<token>` para añadir un token de acceso
:::


## Uso

```sh
x fjo [OPTIONS] [FLAGS] [SUB_COMMAND]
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
| `--cfg` | Gestionar la configuración de fjo |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x fjo repo](/es/mod/fjo/repo.md) | Gestión de repositorios |
| [x fjo issue](/es/mod/fjo/issue.md) | Gestión de incidencias del repositorio |
| [x fjo user](/es/mod/fjo/user.md) | Gestión de usuarios |
| [x fjo org](/es/mod/fjo/org.md) | Gestión de organizaciones |
| [x fjo team](/es/mod/fjo/team.md) | Gestión de equipos |
| [x fjo notification](/es/mod/fjo/notification.md) | Gestión de notificaciones |
| [x fjo avatar](/es/mod/fjo/avatar.md) | Gestión de la libreta de direcciones del usuario |
| [x fjo init](/es/mod/fjo/init.md) | Inicializar la configuración en modo interactivo |
| [x fjo cl](/es/mod/fjo/cl.md) | atajo para `x fjo repo clone` |
| [x fjo pr](/es/mod/fjo/pr.md) | Gestión de pull requests del repositorio |
