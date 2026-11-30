---
url: /es/mod/umami/site.md
---
# x umami site

Gestionar y rastrear operaciones del sitio web

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x umami site ls](#x-umami-site-ls) | Listar todos los sitios web rastreados |
| [x umami site create](#x-umami-site-create) | Crear un sitio web |
| [x umami site active](#x-umami-site-active) | Obtiene el número de usuarios activos en un sitio web |
| [x umami site event](#x-umami-site-event) | Obtiene los eventos dentro de un rango de tiempo dado |
| [x umami site pv](#x-umami-site-pv) | Obtiene las visitas de página dentro de un rango de tiempo dado |
| [x umami site stats](#x-umami-site-stats) | Obtiene estadísticas resumidas del sitio web |
| [x umami site metric](#x-umami-site-metric) | Obtiene métricas para un rango de tiempo dado |
| [x umami site reset](#x-umami-site-reset) | Restablece un sitio web eliminando todos los datos relacionados con él |


### x umami site ls

Listar todos los sitios web rastreados


- **Ejemplos**:

Listar sitios web (interactivo por defecto)

```sh
x umami site ls
```

Listar en CSV

```sh
x umami site ls --csv
```

Listar en TSV

```sh
x umami site ls --tsv
```

Listar en JSON

```sh
x umami site ls --json
```

- **Uso**:

```sh
x umami site ls
```

### x umami site create

Crear un sitio web


- **Ejemplos**:

Crear un sitio web

```sh
x umami site create mysite example.com
```

Crear sitio web en un equipo

```sh
x umami site create mysite example.com --teamId <team-id>
```

Crear sitio web con ID de uso compartido

```sh
x umami site create mysite example.com --shareId <share-id>
```

- **Uso**:

```sh
x umami site create <#1> <#2>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | El nombre del sitio web en Umami |
| `#2` | El dominio completo del sitio web rastreado |


### x umami site active

Obtiene el número de usuarios activos en un sitio web


- **Ejemplos**:

Obtener usuarios activos de un sitio web (tabla interactiva por defecto)

```sh
x umami site active x-cmd
```

Obtener usuarios activos (datos sin procesar)

```sh
x umami site active x-cmd --raw
```

Obtener usuarios activos en formato JSON

```sh
x umami site active x-cmd --json
```

Obtener usuarios activos por ID de sitio web

```sh
x umami site active .id=abc123
```

- **Uso**:

```sh
x umami site active <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | sitio web &lt;name&gt; o .id=&lt;websiteId&gt; |


### x umami site event

Obtiene los eventos dentro de un rango de tiempo dado


- **Ejemplos**:

Obtener eventos del sitio web (tabla interactiva por defecto)

```sh
x umami site event x-cmd
```

Obtener eventos del sitio web (datos sin procesar)

```sh
x umami site event x-cmd --raw
```

Obtener eventos del sitio web en formato JSON

```sh
x umami site event x-cmd --json
```

Obtener eventos por día

```sh
x umami site event x-cmd --unit day
```

Obtener eventos en un rango de tiempo

```sh
x umami site event x-cmd --startAt 0 --endAt 9999999999999
```

Obtener eventos con zona horaria

```sh
x umami site event x-cmd --timezone America/New_York
```

- **Uso**:

```sh
x umami site event <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | sitio web &lt;name&gt; o .id=&lt;websiteId&gt; |


### x umami site pv

Obtiene las visitas de página dentro de un rango de tiempo dado


- **Ejemplos**:

Obtener visitas de página (tabla interactiva por defecto)

```sh
x umami site pv x-cmd
```

Obtener visitas de página (datos sin procesar)

```sh
x umami site pv x-cmd --raw
```

Obtener visitas de página en formato JSON

```sh
x umami site pv x-cmd --json
```

Obtener visitas de página por día

```sh
x umami site pv x-cmd --unit day
```

Obtener visitas de página por mes

```sh
x umami site pv x-cmd --unit month
```

Obtener visitas de página en un rango de tiempo

```sh
x umami site pv x-cmd --startAt 0 --endAt 9999999999999
```

Obtener visitas de página con zona horaria

```sh
x umami site pv x-cmd --timezone America/New_York
```

- **Uso**:

```sh
x umami site pv <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | sitio web &lt;name&gt; o .id=&lt;workflow_id&gt; |


### x umami site stats

Obtiene estadísticas resumidas del sitio web


- **Ejemplos**:

Obtener estadísticas del sitio web (tabla interactiva por defecto)

```sh
x umami site stat x-cmd
```

Obtener salida en formato sin procesar

```sh
x umami site stat x-cmd --raw
```

Obtener estadísticas en formato JSON

```sh
x umami site stat x-cmd --json
```

Filtrar estadísticas por país

```sh
x umami site stat x-cmd --country CN
```

Filtrar estadísticas por sistema operativo

```sh
x umami site stat x-cmd --os linux
```

- **Uso**:

```sh
x umami site stats <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | sitio web &lt;name&gt; o .id=&lt;websiteId&gt; |


### x umami site metric

Obtiene métricas para un rango de tiempo dado


- **Ejemplos**:

Obtener estadísticas de URL (tabla interactiva por defecto)

```sh
x umami site metric x-cmd --type url
```

Obtener estadísticas de URL (datos sin procesar)

```sh
x umami site metric x-cmd --type url --raw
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

Obtener estadísticas de eventos

```sh
x umami site metric x-cmd --type event
```

Obtener las 10 URL principales

```sh
x umami site metric x-cmd --type url --limit 10
```

Obtener distribución por país en un rango de tiempo

```sh
x umami site metric x-cmd --type country --startAt 0 --endAt 9999999999999
```

- **Uso**:

```sh
x umami site metric <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | sitio web &lt;name&gt; o .id=&lt;workflow_id&gt; |


### x umami site reset

Restablece un sitio web eliminando todos los datos relacionados con él


- **Ejemplos**:

Restablecer el sitio web (eliminar todos los datos)

```sh
x umami site reset x-cmd
```

Restablecer el sitio web por ID

```sh
x umami site reset .id=abc123
```

- **Uso**:

```sh
x umami site reset <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | sitio web &lt;name&gt; o .id=&lt;workflow_id&gt; |
