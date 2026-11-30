---
url: /es/mod/gpu/cookbook-1.md
---

# Comprueba la carga de la GPU en macOS, sin más saltos entre ventanas

Comprobar la carga de la GPU en macOS es sorprendentemente complicado: el Informe del Sistema solo tiene información de hardware y el Monitor de Actividad no muestra la utilización de la GPU. Cuando ejecutas modelos o depuras problemas gráficos, a menudo quieres saber si la GPU está haciendo realmente algo, pero no hay un único sitio donde ver a la vez la información de hardware y la carga actual.

`x gpu` combina la información de hardware y la carga en tiempo real en un solo comando.

## Inicio rápido

```bash
x gpu          # información de hardware + carga en tiempo real
```

![x gpu](/es/image/mod/gpu.1_1.webp)

Subcomandos según lo que necesites:

- **`x gpu`**: información de hardware y carga en tiempo real en una sola vista, la más completa
- **`x gpu info`**: solo información de hardware: modelo de GPU, número de núcleos, versión de Metal y otros campos estáticos
- **`x gpu stat`**: solo carga en tiempo real: utilización de la GPU y uso de memoria

## FAQ

### Q: ¿Qué métricas incluye la utilización de la GPU?

`x gpu stat` muestra tres dimensiones de utilización: **GPU utilization** (carga de cómputo global), **Renderer utilization** (carga de la canalización de renderizado) y **Tiler utilization** (carga del procesamiento de vértices). Necesitas las tres para valorar bien la actividad de la GPU: mirar solo una puede inducir a error.

### Q: ¿Por qué info muestra también información de las pantallas?

El `system_profiler SPDisplaysDataType` de macOS informa de la GPU y de las pantallas en el mismo sitio. `x gpu info` mantiene ese comportamiento, así que es fácil evaluar en un solo comando la capacidad gráfica completa de la máquina: especificaciones de la GPU, capacidades de Metal y pantallas conectadas.

### Q: ¿Cómo se relacionan los campos de capacidades de Metal con el rendimiento real?

`raytracing: True` significa que el hardware admite aceleración de ray tracing, pero el rendimiento real depende del modelo de GPU: el ray tracing de un M1 está muy por debajo de un M3. Estos campos sirven mejor para **determinar la disponibilidad de funciones** (si puede ejecutarse) que para evaluar el rendimiento (cómo de rápido). Para valorar el rendimiento, usa la utilización en tiempo real de `x gpu stat`.

### Q: ¿Por qué no puedo leer los datos de utilización de las GPU NVIDIA en Linux?

`x gpu stat` lee `gpu_busy_percent` y `mem_busy_percent` de `/sys/class/drm/card*/device/` en Linux, sin dependencias. Sin embargo, el driver propietario de NVIDIA (el módulo de kernel `nvidia`) **no expone los datos completos de utilización a través del subsistema DRM**: puede que en `/sys/class/drm/` no haya las entradas correspondientes o que los datos estén vacíos.

### Q: ¿Qué diferencia hay entre los datos de la GPU integrada y la dedicada en portátiles con dos GPU?

Los portátiles Linux suelen llevar una GPU integrada (Intel/AMD) más una GPU dedicada (NVIDIA). `x gpu` lista todos los dispositivos GPU bajo `/sys/class/drm/`, pero ten en cuenta:

- Los datos de utilización de la GPU integrada suelen estar completos y disponibles
- Los datos de utilización de la GPU dedicada dependen del tipo de driver
- Después de cambiar la GPU activa (por ejemplo con `prime-run` u `optimus-manager`), usa `x gpu info --fresh` para forzar la actualización de la caché
