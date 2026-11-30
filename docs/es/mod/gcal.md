---
url: /es/mod/gcal.md
---
# x gcal

Este módulo de mejora proporciona un envoltorio alrededor de GNU gcal para simplificar la configuración y la personalización del comportamiento, ampliando además su funcionalidad.

## Ejemplos

Iniciar la configuración interactiva para establecer el código de país y el formato de calendario

```sh
x gcal --init
```

Imprimir el calendario de este mes.

```sh
x gcal
```

Imprimir un calendario del año 2025.

```sh
x gcal 2025
```

Listar todos los códigos de país admitidos para los festivos

```sh
x gcal cc
```

Configurar el calendario para que use los festivos oficiales de China

```sh
x gcal --cfg cc=CN
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gcal -hh](/es/mod/gcal/-hh.md) | Mostrar el texto de ayuda extendido y salir del programa |
| [x gcal -L](/es/mod/gcal/-L.md) | Mostrar la licencia del software y salir del programa |
| [x gcal -V](/es/mod/gcal/-V.md) | Mostrar la información de versión y salir del programa |
| [x gcal -p](/es/mod/gcal/-p.md) | Dirigir la salida a través del paginador externo `less` |
| [x gcal init](/es/mod/gcal/init.md) | Inicializar la configuración en modo interactivo |
| [x gcal cfg](/es/mod/gcal/cfg.md) | Gestionar los archivos de configuración y las preferencias, como el código de país y el tipo de calendario |
| [x gcal cur](/es/mod/gcal/cur.md) | Gestión de los valores por defecto de la sesión actual |
| [x gcal cc](/es/mod/gcal/cc.md) | Mostrar los códigos de país admitidos para la configuración de festivos |
| [x gcal --runmain](/es/mod/gcal/--runmain.md) | Ejecutar directamente el comando gcal (se usará primero el gcal instalado en el sistema; de lo contrario, se usará el gcal proporcionado por pixi exec). |
