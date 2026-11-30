---
url: /es/mod/display.md
---
# x display

Herramienta de visualización con cuatro modos:
- "x display" (por defecto = sum): información detallada de visualización + tabla compacta de pantallas
- "x display info": propiedades detalladas de la pantalla en formato key:value

  (nombre, tipo, resolución, frecuencia de actualización, conexión, serie, ID de producto/fabricante)
- "x display ls": tabla compacta (DISPLAY, TYPE, RESOLUTION, REFRESH, CONNECTION)
- "x display stat": estado de la pantalla en tiempo real (brillo)

Compatible multiplataforma (macOS/Linux/Windows) con soporte de color TTY.

Fuentes de datos:

  macOS — system_profiler SPDisplaysDataType (texto + JSON)

  Linux — xrandr (con respaldo en /sys/class/drm)

  Windows — wmic Win32_DesktopMonitor

## Ejemplos

Ejemplo: Mostrar una vista general completa (tabla info + ls)

```sh
x display
```

Ejemplo: Mostrar solo los detalles de la pantalla

```sh
x display info
```

Ejemplo: Forzar la actualización de la caché y obtener de nuevo la información de la pantalla

```sh
x display info --fresh
```

Ejemplo: Listar las pantallas en una tabla compacta

```sh
x display ls
```

Ejemplo: Mostrar el estado del brillo en tiempo real

```sh
x display stat
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x display sum](/es/mod/display/sum.md) | Mostrar una vista general completa (equivalente a x display). |
| [x display info](/es/mod/display/info.md) | Mostrar las propiedades detalladas de la pantalla en formato key:value. |
| [x display ls](/es/mod/display/ls.md) | Mostrar una tabla compacta de pantallas. |
| [x display stat](/es/mod/display/stat.md) | Mostrar el estado de la pantalla en tiempo real. |
