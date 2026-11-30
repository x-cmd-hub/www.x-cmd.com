---
url: /es/mod/gddy.md
---
# x gddy

Gestionar el sitio web de Godaddy mediante comandos de terminal


::: tip Obtén la clave de API y la clave secreta de godaddy: https://developer.godaddy.com/keys
- En el entorno interactivo puedes usar `x gddy init` para inicializar la configuración. La configuración se guardará localmente.
- También puedes ejecutar el comando `x gddy --cfg key=<key> secret=<secret>` para añadir un token de acceso.
- - Establece la clave y el secreto para el entorno de producción
- x gddy &lt;subcmd&gt;, si subcmd no es un subcomando válido, se tratará como un nombre de dominio y x comprobará si está disponible
:::


## Ejemplos

Listar todos los dominios de la cuenta actual

```sh
x gddy domain ls
```

Comprobar si el dominio google.com está disponible para comprar

```sh
x gddy search google.com
```

Añadir a la dominio especificado x-net.org un registro DNS llamado "hjj" con los datos "114.34.18.48"

```sh
x gddy domain record add --name hjj --data "114.34.18.48" x-net.org
```

Eliminar el registro DNS llamado "hjj" del dominio especificado x-net.org

```sh
x gddy domain record rm --name hjj  x-net.org
```

Eliminar el registro DNS llamado "hjj" del dominio especificado x-net.org

```sh
x gddy domain info x-net.org
```
## Introducción



El módulo gddy es una encapsulación de la API de Godaddy hecha por X-CMD, implementada con posix shell, awk y curl.



## Resumen de funciones



El módulo gddy ofrece principalmente las funciones de uso más habitual: consultar información de dominios y administrar los registros DNS de un dominio, es decir, añadir, eliminar y modificar la configuración DNS.

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gddy domain](/es/mod/gddy/domain.md) | Gestión de dominios |
| [x gddy search](/es/mod/gddy/search.md) | Determinar si el dominio especificado está disponible (se requieren al menos 20 dominios en la cuenta para usar esta API) |
| [x gddy init](/es/mod/gddy/init.md) | Inicializar la configuración |
| [x gddy --cfg](/es/mod/gddy/--cfg.md) | Gestionar la configuración de godaddy |
