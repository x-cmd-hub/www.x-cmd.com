---
url: /es/mod/scoop.md
---
# x scoop

Módulo mejorado basado en scoop, que ofrece descarga automática, búsqueda eficiente, aceleración de espejos y completado de comandos para una integración fluida con el shell

## Ejemplos

Listar el software instalado

```sh
x scoop ls/list
```

Activar aria2 para descargar paquetes usando varios hilos

```sh
x scoop aria2 enable
```

Ver información detallada sobre Telegram

```sh
x scoop info telegram --verbose
```

No usar la caché local y volver a descargar la última versión de Telegram desde la fuente remota

```sh
x scoop install telegram --no-cache
```

Ver los buckets disponibles actualmente

```sh
x scoop bucket list
```

Agregar un bucket conocido

```sh
x scoop bucket add <bucket>
```

Agregar un bucket de un tercero

```sh
x scoop bucket add <name> <repo>
```

Descargar desde un bucket de terceros

```sh
x scoop install <bucket name>/<app_name>
```

Usar comandos nativos de proxy

```sh
x scoop config proxy 127.0.0.0:8888
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x scoop qs](/es/mod/scoop/qs.md) | Usa scoop-search para encontrar rápidamente las aplicaciones disponibles. |
| [x scoop aria2](/es/mod/scoop/aria2.md) | Activar/desactivar aria2 |
| [x scoop config](/es/mod/scoop/config.md) | Obtener o establecer valores de configuración |
| [x scoop proxy](/es/mod/scoop/proxy.md) | Usar un proxy con el módulo proxy de x-cmd |
| [x scoop mirror](/es/mod/scoop/mirror.md) | Mostrar o cambiar el espejo actual usado por Scoop |
| [x scoop ls](/es/mod/scoop/ls.md) | Listar las aplicaciones instaladas |
| [x scoop la](/es/mod/scoop/la.md) | Listar todo el software que se puede instalar |
| [x scoop ddgo](/es/mod/scoop/ddgo.md) | Usar DuckDuckGo para buscar información relevante en github.com/ScoopInstaller |
| [x scoop ddgoai](/es/mod/scoop/ddgoai.md) | Usar DuckDuckGo y el módulo de IA para resumir y filtrar información relevante de github.com/ScoopInstaller |
| [x scoop --](/es/mod/scoop/--.md) | Ejecutar el comando nativo de scoop |
