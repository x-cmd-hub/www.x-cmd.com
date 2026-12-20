---
url: /es/mod/usb.md
---
# x usb

Herramienta USB: tres modos (x usb, x usb info, x usb ls), multiplataforma, color TTY


::: tip Herramienta USB con tres modos:
- "x usb" (predeterminado = sum): información detallada del dispositivo + tabla compacta de dispositivos
- "x usb info": información detallada del dispositivo USB en formato key:value

  (nombre, proveedor, serial, velocidad, ID de producto, ID de proveedor, versión del dispositivo, ubicación)
- "x usb ls": tabla compacta de dispositivos (DEVICE, VENDOR, SPEED, SERIAL)

Multiplataforma (macOS/Linux) con soporte de color TTY.

La velocidad muestra etiquetas legibles: 12M (USB 1.1), 480M (USB 2.0),

5G (USB 3.0), 10G (USB 3.1/3.2).
:::


## Ejemplos

Ejemplo: Mostrar una descripción completa de USB (tabla info + ls)

```sh
x usb
```

Ejemplo: Mostrar solo la información detallada del dispositivo USB

```sh
x usb info
```

Ejemplo: Listar dispositivos USB en una tabla compacta

```sh
x usb ls
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x usb sum](/es/mod/usb/sum.md) | Mostrar una descripción completa de USB (equivalente a x usb). |
| [x usb info](/es/mod/usb/info.md) | Mostrar información detallada del dispositivo USB en formato key:value. |
| [x usb ls](/es/mod/usb/ls.md) | Mostrar una tabla compacta de dispositivos USB. |
