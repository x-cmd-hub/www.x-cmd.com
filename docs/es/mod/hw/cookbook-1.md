---
url: /es/mod/hw/cookbook-1.md
---

# Conéctate por SSH a una máquina desconocida y un comando revela todos los periféricos

Te conectas por SSH a una máquina que no conoces y quieres saber qué periféricos tiene: Bluetooth, cámara, batería, Thunderbolt... comprobarlo uno por uno es tedioso. `system_profiler` escupe un muro de texto y lo útil se esconde ahí dentro.

`x hw` lo saca todo de una vez: tabla resumen más las interfaces de red, para hacerte una idea rápida del hardware de la máquina. ¿Has conectado algo nuevo y no sabes si se reconoce? Ejecuta `x hw ls` y compruébalo.

## Inicio rápido

```bash
x hw          # resumen de periféricos + interfaces de red
```

![x hw](/es/image/mod/hw.1_1.webp)

`x hw` ofrece tres modos de salida según lo que necesites:

- **Modo por defecto**: tabla resumen de periféricos y lista de interfaces de red, para un vistazo rápido al hardware de la máquina
- **`x hw info`**: información detallada de periféricos en formato key:value, cuando necesitas parámetros concretos
- **`x hw ls`**: tabla compacta con nombres de dispositivos e información clave, para confirmar si un dispositivo se ha reconocido

## FAQ

### Q: ¿Los datos son en tiempo real?

No del todo. Los datos de `system_profiler` se cachean durante 1 día, mientras que los dispositivos HID (teclado, ratón, trackpad) se consultan en tiempo real vía `ioreg`. Si necesitas los datos más recientes, usa `x hw --fresh` para forzar la actualización.

### Q: ¿Por qué Linux y macOS muestran periféricos distintos?

Los dos sistemas usan fuentes de datos distintas. macOS consulta mediante `system_profiler` e `ioreg`, mientras que Linux usa `/sys/class`, `bluetoothctl`, `pactl`, `ip link` y otras interfaces. Los tipos de periférico y los campos admitidos varían entre plataformas: eso lo determinan las interfaces subyacentes.
