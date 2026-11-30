---
url: /es/mod/usb/cookbook-1.md
---

# Velocidades de dispositivos USB de un vistazo, sin más cálculos mentales entre 2.0 y 3.0

Revisar los dispositivos USB en macOS es un pain: la salida de `ioreg` es prácticamente ilegible. `lsusb` está mejor, pero muestra las velocidades como valores brutos. Ves `480000000` y tienes que deducir tú mismo que se trata de los 480Mbps del USB 2.0. Cálculos mentales solo para saber a qué velocidad va un dispositivo.

`x usb` etiqueta las velocidades directamente como 12M, 480M, 5G, 10G: la respuesta de un vistazo.

## Inicio rápido

```bash
x usb          # información detallada + tabla compacta (equivale a x usb sum)
```

![x usb](/es/image/mod/usb.1_1.webp)

Tres modos de salida:

- **`x usb`** (o sea, **`x usb sum`**): información detallada y tabla compacta juntas, sin estar cambiando de una a otra
- **`x usb info`**: solo información detallada, con fabricante, nombre del producto, versión del protocolo y más
- **`x usb ls`**: solo la tabla compacta: nombre del dispositivo, fabricante, velocidad, número de serie

## FAQ

### ¿Por qué algunos dispositivos no muestran velocidad?

Los dispositivos del bus interno (como el trackpad de un MacBook, la cámara o el módulo Bluetooth) usan conexiones USB internas que puede que no indiquen las velocidades USB estándar. Esses dispositivos quizá no muestren un valor de velocidad en la lista, y es normal. Si solo te importan las velocidades de discos externos o hubs, simplemente ignora estos dispositivos internos.

### ¿Qué significan 12M, 480M, 5G, 10G?

Son etiquetas de velocidad legibles: **12M** = USB 1.x/2.0 Full Speed (12 Mbps), **480M** = USB 2.0 Hi-Speed (480 Mbps), **5G** = USB 3.0/3.1 Gen 1 (5 Gbps), **10G** = USB 3.1 Gen 2/3.2 (10 Gbps). No hace falta memorizar los números de versión de USB: mira directamente la velocidad.
