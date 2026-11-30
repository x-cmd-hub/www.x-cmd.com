---
url: /es/mod/cpu.md
---
# x cpu

Herramienta de CPU con tres modos:
- "x cpu" (predeterminado = sum): información estática + carga en tiempo real, todo en una vista
- "x cpu info": solo información estática del hardware (modelo, caché, funciones ARM, etc.)
- "x cpu stat": solo carga de CPU en tiempo real (total + uso por núcleo)

También admite la detección de orden de bytes. multiplataforma con salida unificada.


::: tip
En los Mac con Apple Silicon (p. ej. M1/M2/M3), los 2 primeros núcleos (cpu0, cpu1) son núcleos de eficiencia (E-cores), mientras que los 8 restantes son núcleos de rendimiento (P-cores). Ejecute `x cpu` o `x cpu stat` para ver la carga en tiempo real por núcleo y el tipo de núcleo.
:::


## Ejemplos

Ejemplo: Mostrar una vista completa de la CPU (info + stat)

```sh
x cpu
```

Ejemplo: Mostrar solo la información estática del hardware de la CPU

```sh
x cpu info
```

Ejemplo: Mostrar información básica de la CPU

```sh
x cpu info --simple
```

Ejemplo: Mostrar solo la carga de CPU en tiempo real

```sh
x cpu stat
```

Ejemplo: Detectar el orden de bytes del sistema

```sh
x cpu endianness
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x cpu sum](/es/mod/cpu/sum.md) | Primero muestra todos los campos estáticos del hardware y luego añade las estadísticas de carga de CPU en tiempo real (igual que ejecutar "x cpu" sin argumentos) |
| [x cpu info](/es/mod/cpu/info.md) | Mostrar solo la información estática del hardware de la CPU — sin estadísticas de carga. |
| [x cpu stat](/es/mod/cpu/stat.md) | Mostrar solo las estadísticas de carga de CPU en tiempo real — sin información del hardware. |
| [x cpu endianness](/es/mod/cpu/endianness.md) | Detectar el orden de bytes del sistema (l para little-endian, b para big-endian) |
