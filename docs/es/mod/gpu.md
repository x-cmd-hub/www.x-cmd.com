---
url: /es/mod/gpu.md
---
# x gpu

Herramienta de GPU con tres modos (sum/info/stat), multiplataforma con formato de salida unificado


::: tip
¿Quieres una vista completa? `x gpu` combina info (capacidades de hardware) y stat (carga en vivo)
:::

::: tip
¿Recopilar estadísticas en un script? `x gpu stat` solo imprime uso/memoria en vivo, apto para tuberías
:::

::: tip
¿Necesitas capacidades de Metal, pantalla y tasa de refresco? `x gpu info` omite la utilización
:::

::: tip
En macOS, info se almacena en caché 1 día por defecto; añade `--fresh` para volver a ejecutar system_profiler/ioreg
:::

::: tip
¿Solo lo básico? `x gpu info --simple` omite los campos extra de Metal API e IOKit
:::


## Ejemplos

Ejemplo: Mostrar un resumen completo de la GPU (info + stat)

```sh
x gpu
```

Ejemplo: Mostrar solo la información estática de hardware de la GPU

```sh
x gpu info
```

Ejemplo: Mostrar la información básica de la GPU

```sh
x gpu info --simple
```

Ejemplo: Forzar la actualización de caché y obtener de nuevo la info de la GPU

```sh
x gpu info --fresh
```

Ejemplo: Mostrar solo la utilización de la GPU en tiempo real

```sh
x gpu stat
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x gpu sum](/es/mod/gpu/sum.md) | Combina "x gpu info" y "x gpu stat" en una sola salida (igual que ejecutar "x gpu" directamente) |
| [x gpu info](/es/mod/gpu/info.md) | Mostrar solo la información estática de hardware de la GPU, sin estadísticas de utilización |
| [x gpu stat](/es/mod/gpu/stat.md) | Mostrar solo la utilización y el uso de memoria de la GPU en tiempo real, sin información de hardware |
