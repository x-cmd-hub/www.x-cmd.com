---
url: /es/mod/display/cookbook-1.md
---

# ¿Varios monitores te confunden? x display los coloca en una tabla

Con varios monitores conectados, averiguar cuál es cuál, qué resolución tienen y por qué puerto están conectados significa bucear en los ajustes del sistema, haciendo clic sin parar. Depurar problemas de visualización es aún peor: macOS no tiene un comando directo para consultar el brillo en tiempo real de cada pantalla.

`x display` lo coloca todo en una sola tabla.

## Inicio rápido

```bash
x display          # información detallada + tabla compacta
```

![x display](/es/image/mod/display.1_1.webp)

Dos modos para alternar:

- **`x display`**: información detallada y tabla compacta juntas, la vista más completa
- **`x display ls`**: solo la tabla compacta: resolución, frecuencia de actualización, tipo de conexión y marca de pantalla principal
- **`x display stat`**: brillo en tiempo real de cada pantalla

## FAQ

### P: ¿Por qué info muestra una resolución distinta de la que veo?

Los monitores Retina de macOS tienen dos conceptos: "resolución lógica" y "resolución física en píxeles". Ajustes del Sistema muestra la resolución lógica (por ejemplo, 2560x1440), mientras que `x display info` también muestra la resolución en píxeles (por ejemplo, 5120x2880). Las dos guardan una relación de 2x: no es un error de visualización.

### P: ¿Por qué falta el brillo de una pantalla en stat?

`x display stat` obtiene el brillo mediante la API CoreDisplay (macOS) o xrandr (Linux). Algunos monitores externos no admiten consultas de brillo (sobre todo los modelos HDMI más antiguos), así que para esas pantallas faltan los valores de brillo. Consulta la sección "DDC/CI y control del brillo" de arriba para más detalles.

### P: ¿Qué tipos de conexión hay?

`x display` muestra el tipo de conexión del monitor. Los tipos habituales incluyen: **HDMI**, **USB-C / DisplayPort** (USB-C Alt Mode), **Thunderbolt**. El tipo exacto depende de la conexión real entre el monitor y el cable, y en macOS se obtiene mediante `system_profiler`.

### P: ¿El monitor nuevo no aparece en ls tras conectarlo en caliente?

Los datos de las pantallas están en caché. Después de conectarlo en caliente, usa el flag `--fresh` para forzar una actualización:

```bash
x display ls --fresh       # volver a detectar todas las pantallas
```
