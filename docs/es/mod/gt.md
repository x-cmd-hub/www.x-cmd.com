---
url: /es/mod/gt.md
---
# x gt

Gestiona el trabajo en Gitee desde la línea de comandos


::: tip Obtener el token de acceso de Gitee: https://gitee.com/profile/personal_access_tokens
- En el modo interactivo, usa `x gt init` para inicializar la configuración. La configuración se guardará localmente.
- Ejecuta el comando `x gt --cfg token=<token>` para añadir un token de acceso.
:::


## Ejemplos

Obtener información del usuario actual

```sh
x gt user info
```

UI interactiva para mostrar los repositorios del usuario actual

```sh
x gt repo ls
```

Subir un archivo como adjunto de una versión

```sh
x gt repo release attachment upload --repo <owner>/<repo> --release_id <release_id> <file_path>
```
## Introducción



El módulo gt es una forma ligera y eficiente de gestionar los flujos de trabajo de Gitee. Lo creó el equipo de x-cmd encapsulando el módulo Gitee CLI con Shell y AWK y apoyándose en la API de Gitee.


- Como uno de los módulos de x-cmd, el módulo gt ofrece una funcionalidad lista para usar y un completado de línea de comandos amigable.
- El diseño de los comandos del módulo gt sigue los principios de la CLI de x-cmd, lo que garantiza la coherencia con las demás herramientas CLI de x-cmd.
- Gracias al sistema TUI de x-cmd, ofrece una interfaz de interacción en la línea de comandos consistente y fácil de usar.

## Uso

```sh
x gt [OPTIONS] [FLAGS] [SUB_COMMAND]
```

## Opciones

| Nombre, abreviatura | Valor predeterminado | Descripción |
| ------- | ------- | ------- |
| `--config` &lt;path&gt; |  | La ruta del archivo de configuración utilizado por la orden actual |
| `--profile` &lt;name&gt; |  | El nombre del perfil de configuración utilizado por la orden actual |


## Indicadores

| Nombre, abreviatura | Descripción |
| ------- | ------- |
| `--cur` | Gestión de valores por defecto de la sesión actual |
| `--cfg` | Gestión de la configuración de gt |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gt repo](/es/mod/gt/repo.md) | Gestión de repositorios |
| [x gt user](/es/mod/gt/user.md) | Gestión de usuarios |
| [x gt org](/es/mod/gt/org.md) | Gestión de organizaciones |
| [x gt enterprise](/es/mod/gt/enterprise.md) | Gestión de empresas |
| [x gt issue](/es/mod/gt/issue.md) | Gestión de incidencias |
| [x gt pr](/es/mod/gt/pr.md) | Gestión de pull requests |
| [x gt notification](/es/mod/gt/notification.md) | Gestión de notificaciones |
| [x gt codeurl](/es/mod/gt/codeurl.md) | Obtener la URL de origen de Gitee |
| [x gt avatar](/es/mod/gt/avatar.md) | Gestión de la libreta de direcciones del usuario |
| [x gt init](/es/mod/gt/init.md) | Inicializar la configuración en modo interactivo |
| [x gt cl](/es/mod/gt/cl.md) | Abreviatura de `x gt repo clone` |
