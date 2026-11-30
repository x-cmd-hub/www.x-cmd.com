---
url: /es/mod/ccmd.md
---
# x ccmd

Almacena en caché los resultados de la ejecución de comandos para no volver a ejecutar

comandos que consumen mucho tiempo.

Soporta tiempo de expiración de la caché (formato n[smhdw]), invalidación y actualización

automáticas.

Ideal para cachear operaciones lentas como curl o consultas complejas.


::: tip **Ejecución predeterminada**: `x ccmd -- <command>` almacena en caché directamente la
salida del comando

**Unidades de tiempo**: s(segundo), m(minuto), h(hora), d(día), w(semana) - predeterminado

1d

**Ejemplo**: `x ccmd 1h -- curl https://api.example.com/data`



**Nota**: el separador -- es obligatorio al usar el subcomando exec, para separar los

argumentos de ccmd del comando a ejecutar
:::


## Ejemplos

Ejemplo: almacenar en caché el resultado del comando ls (1 día por defecto)

```sh
x ccmd -- ls -la
```

Ejemplo: almacenar en caché una petición HTTP durante 1 hora

```sh
x ccmd 1h -- curl https://httpbin.org/get
```

Ejemplo: almacenar en caché una consulta de geolocalización IP durante 30 minutos

```sh
x ccmd 30m -- x ips geo 1.1.1.1
```

Ejemplo: ver la ruta de caché del comando curl

```sh
x ccmd which curl
```

Ejemplo: borrar la caché del comando curl

```sh
x ccmd invalidate curl
```

Ejemplo: borrar todas las cachés

```sh
x ccmd clear
```

Ejemplo: usar un directorio de caché personalizado

```sh
x ccmd setup /tmp/my-cache
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x ccmd which](/es/mod/ccmd/which.md) | Ver la ruta del archivo de caché para el comando especificado |
| [x ccmd clear](/es/mod/ccmd/clear.md) | Borrar todos los archivos de caché |
| [x ccmd invalidate](/es/mod/ccmd/invalidate.md) | Invalidar la caché del comando especificado, se regenerará en la próxima ejecución |
| [x ccmd setup](/es/mod/ccmd/setup.md) | Establecer un directorio de caché personalizado (por defecto usa el directorio temporal del sistema) |
| [x ccmd teardown](/es/mod/ccmd/teardown.md) | Limpiar y eliminar la configuración del directorio de caché personalizado |
| [x ccmd exec](/es/mod/ccmd/exec.md) | Ejecutar el comando y almacenar el resultado en caché (subcomando predeterminado) |
| [x ccmd v1](/es/mod/ccmd/v1.md) | Interfaz de la API v1 (uso interno) |
| [x ccmd _x_cmd_advise_json](/es/mod/ccmd/_x_cmd_advise_json.md) | Generar el JSON de advise (uso interno) |
