---
url: /es/mod/host.md
---
# x host

Gestiona las asignaciones locales de nombre de host a dirección IP mediante el archivo /etc/hosts.

Ofrece edición segura con copia de seguridad automática y manejo de privilegios sudo.


::: tip Use 'x host' o 'x host app' para una visualización interactiva con paginación
Use 'x host cat' para obtener la salida completa en scripts con tuberías

La edición requiere privilegios sudo para /etc/hosts
:::


## Ejemplos

Ejemplo: Mostrar los hosts con paginación consciente del TTY

```sh
x host
```

Ejemplo: Ver todas las asignaciones de nombres de host (compatible con tuberías)

```sh
x host cat
```

Ejemplo: Obtener la dirección IP de localhost

```sh
x host get localhost
```

Ejemplo: Agregar una asignación de dominio de desarrollo local

```sh
x host ed myapp.local=192.168.1.100
```

Ejemplo: Eliminar la asignación de nombres de host

```sh
x host ed -myapp.local
```

Ejemplo: Buscador difuso interactivo para hosts

```sh
x host fz
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x host cat](/es/mod/host/cat.md) | Mostrar el contenido del archivo de hosts |
| [x host get](/es/mod/host/get.md) | Obtener la dirección IP de un nombre de host |
| [x host ed](/es/mod/host/ed.md) | Editar las entradas del archivo de hosts |
| [x host fz](/es/mod/host/fz.md) | Buscador difuso interactivo para hosts |
| [x host app](/es/mod/host/app.md) | Mostrar los hosts con paginación consciente del TTY |
