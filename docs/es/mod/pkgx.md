---
url: /es/mod/pkgx.md
---
# x pkgx

pkgx es un ejecutor universal de herramientas independiente y ligero que ayuda a los desarrolladores a obtener y ejecutar cualquier herramienta de código abierto directamente, sin necesidad de instalarla o configurarla previamente.

Busca resolver los problemas de "versionado" y "disponibilidad inmediata" en el entorno de desarrollo, y su sitio web oficial es https://pkgx.dev/

## Ejemplos

Usar la aplicación interactiva para buscar todos los paquetes disponibles, equivalente a `x pkgx ls`

```sh
x pkgx
```

Usar el software bun sin instalarlo ni registrarlo en el sistema y sin modificar el PATH

```sh
x pkgx bun --eval 'console.log("hello world")'
```

Añadir fzf al entorno de ejecución actual para que el comando fzf pueda ejecutarse directamente

```sh
eval "$(x pkgx +fzf)"
```

Equivalente al comando 'pkgx --help'

```sh
x pkgx -- --help
```

## Uso

```sh
x pkgx [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descripción |
| ------- | ------- |
| `#n` | Extiende los subcomandos u opciones de `pkgx` |


## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x pkgx --install](/es/mod/pkgx/--install.md) | Instalar la versión especificada de pkgx |
| [x pkgx --uninstall](/es/mod/pkgx/--uninstall.md) | Desinstalar pkgx |
| [x pkgx --activate](/es/mod/pkgx/--activate.md) | Activar pkgx |
| [x pkgx --deactivate](/es/mod/pkgx/--deactivate.md) | Desactivar pkgx |
| [x pkgx --upgrade](/es/mod/pkgx/--upgrade.md) | Actualizar pkgx a la última versión. |
| [x pkgx ddgo](/es/mod/pkgx/ddgo.md) | Buscar en el sitio web docs.pkgx.sh el contenido especificado |
| [x pkgx ls](/es/mod/pkgx/ls.md) | Listar los paquetes soportados por pkgx |
| [x pkgx --](/es/mod/pkgx/--.md) | Ejecutar directamente el comando pkgx |
