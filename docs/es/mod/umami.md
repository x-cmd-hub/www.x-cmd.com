---
url: /es/mod/umami.md
---
# x umami

CLI de umami


::: tip Obtener el token de acceso de Umami Cloud: https://umami.is/docs/cloud/api-key
- En el entorno interactivo use `x umami init` para inicializar la configuración. La configuración se guardará localmente.
- Ejecute el comando `x umami --cfg token=<token>` para añadir el token de acceso.
- Endpoint de la API V2: https://api.umami.is (nube) o http://&lt;self-hosted&gt;/api (autoalojado v2)
:::


## Ejemplos

Listar todos los sitios web (tabla interactiva por defecto)

```sh
x umami site ls
```

Listar sitios web en formato CSV

```sh
x umami site ls --csv
```

Listar sitios web en formato TSV

```sh
x umami site ls --tsv
```

Listar sitios web en formato JSON

```sh
x umami site ls --json
```

Listar sitios web en formato YAML

```sh
x umami site ls --yml
```

Crear un sitio web

```sh
x umami site create mysite example.com
```

Obtener estadísticas del sitio web

```sh
x umami site stat x-cmd
```

Obtener estadísticas del sitio web en JSON

```sh
x umami site stat x-cmd --json
```

Obtener visitas de página

```sh
x umami site pv x-cmd
```

Obtener visitas de página por día

```sh
x umami site pv x-cmd --unit day
```

Obtener los usuarios activos ahora

```sh
x umami site active x-cmd
```

Obtener estadísticas de URL

```sh
x umami site metric x-cmd --type url
```

Obtener distribución por país

```sh
x umami site metric x-cmd --type country
```

Obtener estadísticas del navegador

```sh
x umami site metric x-cmd --type browser
```

Obtener estadísticas del sistema operativo

```sh
x umami site metric x-cmd --type os
```

Obtener estadísticas del dispositivo

```sh
x umami site metric x-cmd --type device
```

Obtener estadísticas de referenciadores

```sh
x umami site metric x-cmd --type referrer
```

Obtener eventos del sitio web

```sh
x umami site event x-cmd
```

Restablecer el sitio web (eliminar todos los datos)

```sh
x umami site reset x-cmd
```

Obtener datos de eventos

```sh
x umami event ls x-cmd
```

Obtener estadísticas de campos de eventos

```sh
x umami event field x-cmd
```

Obtener resumen de estadísticas de eventos

```sh
x umami event stat x-cmd
```

Obtener estadísticas de sesión

```sh
x umami session stat x-cmd
```

Obtener información del usuario actual

```sh
x umami me ls --me
```

Obtener los equipos del usuario

```sh
x umami me ls --teams
```

Obtener los sitios web del usuario

```sh
x umami me ls --websites
```

Configurar el token y el endpoint

```sh
x umami --cfg set token=<your-token> endpoint=<endpoint>
```

Mostrar la configuración actual

```sh
x umami --cur
```

Configuración interactiva

```sh
x umami init
```

Crear sitio web en un equipo

```sh
x umami site create mysite example.com --teamId <team-id>
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x umami cfg](/es/mod/umami/cfg.md) | Gestionar la configuración del módulo umami |
| [x umami cur](/es/mod/umami/cur.md) | Configuración del módulo Umami para gestionar la sesión actual |
| [x umami init](/es/mod/umami/init.md) | Inicializar la configuración mediante un formulario interactivo |
| [x umami site](/es/mod/umami/site.md) | Gestionar y rastrear operaciones del sitio web |
| [x umami event](/es/mod/umami/event.md) | Obtener datos de eventos |
| [x umami me](/es/mod/umami/me.md) | Obtener información del usuario actual, equipos y sitios web |
| [x umami session](/es/mod/umami/session.md) | Operaciones relacionadas con la sesión |
