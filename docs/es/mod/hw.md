---
url: /es/mod/hw.md
---
# x hw

Herramienta de periféricos de hardware con tres modos: x hw (predeterminado = sum), x hw info, x hw ls, x hw --fresh. Multiplataforma (macOS/Linux) con soporte de color en TTY.

## Ejemplos

Ejemplo: Mostrar el resumen completo de periféricos (periféricos + red)

```sh
x hw
```

Ejemplo: Mostrar información detallada de periféricos

```sh
x hw info
```

Ejemplo: Listar todos los periféricos en tabla compacta

```sh
x hw ls
```

Ejemplo: Forzar la actualización de la caché y mostrar el resumen

```sh
x hw --fresh
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x hw sum](/es/mod/hw/sum.md) | Subcomando predeterminado (igual que ejecutar x hw solo). Muestra la tabla de resumen de periféricos y luego la tabla de interfaces de red. |
| [x hw info](/es/mod/hw/info.md) | Mostrar información detallada de periféricos en formato key:value. Secciones: Bluetooth, Audio, Cámara, Lector de tarjetas, Batería, Thunderbolt, HID. |
| [x hw ls](/es/mod/hw/ls.md) | Mostrar tabla compacta de dispositivos con columnas: TYPE, DEVICE, DETAIL. |
