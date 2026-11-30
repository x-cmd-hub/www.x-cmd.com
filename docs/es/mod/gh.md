---
url: /es/mod/gh.md
---
# x gh

Gestionar el trabajo de GitHub desde la línea de comandos


::: tip Obtén el token de acceso de GitHub: https://github.com/settings/tokens
- En entornos interactivos puedes usar `x gh init` para inicializar la configuración. La configuración se guardará localmente.
- También puedes ejecutar el comando `x gh --cfg token=<token>` para añadir el token de acceso
:::


## Ejemplos

Obtener información del usuario actual

```sh
x gh user info
```

Interfaz interactiva para mostrar los repositorios del usuario actual

```sh
x gh repo app
```
## Introducción



El módulo gh es una forma ligera y eficiente de gestionar los flujos de trabajo de GitHub. Lo creó el equipo de x-cmd encapsulando el módulo GitHub CLI con Shell y AWK y apoyándose en la API de GitHub.


- Como uno de los módulos de x-cmd, el módulo gh ofrece una funcionalidad lista para usar y un completado de línea de comandos amigable.
- El diseño de los comandos del módulo gh sigue los principios de la CLI de x-cmd, lo que garantiza la coherencia con las demás herramientas CLI de x-cmd.
- Gracias al sistema TUI de x-cmd, ofrece una interfaz de interacción en la línea de comandos consistente y fácil de usar.

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gh repo](/es/mod/gh/repo.md) | gestión de repositorios |
| [x gh issue](/es/mod/gh/issue.md) | gestión de issues del repositorio |
| [x gh pr](/es/mod/gh/pr.md) | gestión de pull requests del repositorio |
| [x gh action](/es/mod/gh/action.md) | gestión de GitHub actions |
| [x gh readme](/es/mod/gh/readme.md) | Descargar el readme |
| [x gh codeurl](/es/mod/gh/codeurl.md) | Obtener la URL de origen de GitHub |
| [x gh anyrun](/es/mod/gh/anyrun.md) | Ejecutor de scripts sin servidor mediante GitHub Actions |
| [x gh package](/es/mod/gh/package.md) | gestión de GitHub packages |
| [x gh secret](/es/mod/gh/secret.md) | gestión de GitHub secrets |
| [x gh user](/es/mod/gh/user.md) | gestión de usuarios |
| [x gh org](/es/mod/gh/org.md) | gestión de organizaciones |
| [x gh team](/es/mod/gh/team.md) | gestión de equipos |
| [x gh ddgo](/es/mod/gh/ddgo.md) | Buscar información relacionada con GitHub usando DuckDuckGo |
| [x gh ddgoai](/es/mod/gh/ddgoai.md) | Buscar información relacionada con GitHub usando DuckDuckGo y el módulo de IA |
| [x gh browse](/es/mod/gh/browse.md) | Abrir la fuente de GitHub en el navegador web |
| [x gh avatar](/es/mod/gh/avatar.md) | gestión de la libreta de direcciones de usuarios |
| [x gh init](/es/mod/gh/init.md) | Inicializar la configuración en modo interactivo |
| [x gh wf](/es/mod/gh/wf.md) | abreviatura de `x gh action workflow` |
| [x gh run](/es/mod/gh/run.md) | abreviatura de `x gh action run` |
| [x gh art](/es/mod/gh/art.md) | abreviatura de `x gh action artifact` |
| [x gh notification](/es/mod/gh/notification.md) | gestión de notificaciones |
| [x gh cl](/es/mod/gh/cl.md) | abreviatura de `x gh repo clone` |
| [x gh search](/es/mod/gh/search.md) | buscar repositorios y temas |
