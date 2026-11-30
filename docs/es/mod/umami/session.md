---
url: /es/mod/umami/session.md
---
# x umami session

Operaciones relacionadas con la sesión

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x umami session stat](#x-umami-session-stat) | Obtener estadísticas de sesión del sitio web |


### x umami session stat

Obtener estadísticas de sesión del sitio web


- **Ejemplos**:

Obtener estadísticas de sesión (tabla interactiva por defecto)

```sh
x umami session stat x-cmd
```

Obtener estadísticas de sesión en formato JSON

```sh
x umami session stat x-cmd --json
```

Obtener estadísticas de sesión en un rango de tiempo

```sh
x umami session stat x-cmd --startAt 0 --endAt 9999999999999
```

Filtrar estadísticas de sesión por país

```sh
x umami session stat x-cmd --country CN
```

Filtrar estadísticas de sesión por sistema operativo

```sh
x umami session stat x-cmd --os linux
```

Filtrar estadísticas de sesión por navegador

```sh
x umami session stat x-cmd --browser chrome
```

Filtrar estadísticas de sesión por dispositivo

```sh
x umami session stat x-cmd --device mobile
```

Filtrar estadísticas de sesión por URL

```sh
x umami session stat x-cmd --url /page
```

Filtrar estadísticas de sesión por referenciador

```sh
x umami session stat x-cmd --referrer google.com
```

- **Uso**:

```sh
x umami session stat <#1>
```

- **Argumentos**:


| Argumento | Descripción |
| ------- | ------- |
| `#1` | sitio web &lt;name&gt; o .id=&lt;websiteId&gt; |
