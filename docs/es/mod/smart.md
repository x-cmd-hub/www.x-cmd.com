---
url: /es/mod/smart.md
---
# x smart

smartctl es una herramienta para controlar y supervisar discos, utilizada para comprobar el estado de salud de los discos, incluidos los datos SMART (Self-Monitoring, Analysis, and Reporting Technology).

Este módulo ayuda a los usuarios a usar rápidamente la herramienta smartctl sin necesidad de instalarla y ofrece una forma interactiva de listar los dispositivos de disco locales, para que sea fácil elegir el disco que se desea comprobar.


::: tip El comando smartctl debe ejecutarse con privilegios de root para poder acceder a los datos SMART del disco.
Si eres un usuario de Linux, el módulo sudo se invocará automáticamente para ejecutar el comando, sin necesidad de añadir el prefijo sudo
:::


## Ejemplos

Listar todas las rutas de disco disponibles

```sh
x smart --ls
```

Abrir una interfaz de usuario interactiva para elegir el disco y mostrar toda la información SMART

```sh
x smart
```

muestra toda la información SMART del disco /dev/disk0 en macOS

```sh
x smart -a /dev/disk0
```

Generar un informe con Gemini basándose en la información SMART del disco

```sh
x smart -a /dev/disk0 | @gemini generate a report
```

Abrir una sesión interactiva de Gemini para discutir la información SMART del disco

```sh
x smart -a /dev/disk0 | @gemini
```

Buscar en el sitio web smartmontools.com contenido relacionado con "disk health" y mostrar los resultados de búsqueda en un formato de tabla interactivo.

```sh
x smart : disk health
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x smart --app](/es/mod/smart/--app.md) | Mostrar interactivamente toda la información SMART del disco |
| [x smart --ls](/es/mod/smart/--ls.md) | Listar las rutas de disco disponibles |
| [x smart ddgo](/es/mod/smart/ddgo.md) | Buscar información relevante en el sitio web smartmontools.com usando DuckDuckGo |
