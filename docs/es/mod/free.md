---
url: /es/mod/free.md
---
# x free

Mostrar resumen de memoria + los 10 mayores consumidores de memoria (agrupación inteligente por defecto). Linux usa PSS para evitar contar dos veces la memoria compartida; macOS usa footprint para un uso exacto de la memoria


::: tip 【Modelo de memoria de Linux】
Ecuación básica:

  total = used + free + buff/cache



Significado de las columnas:

  total     : Memoria física total

  used      : Memoria usada (= total - free - buff/cache)

  free      : Memoria completamente libre

  shared    : Memoria compartida tmpfs/shm (subconjunto de buff/cache, normalmente no recuperable)

  buff/cache: Páginas de caché de archivos (recuperables, pero la parte compartida normalmente no)

  available : Memoria disponible estimada (≈ free + caché recuperable, calculada por el kernel)
:::

::: tip 【Modelo de memoria de macOS】
Campos de la capa Detail:

  hardware   : Reservado por hardware (= hw.memsize - hw.memsize_usable)

  wired      : Reservado por el kernel (= Pages wired down), no se puede intercambiar ni comprimir

  compressed : Datos comprimidos (= Pages occupied by compressor)

  app        : Conjunto de trabajo de las aplicaciones (= Anonymous - purgeable)

  purgeable  : Caché recuperable (= Pages purgeable)

  cache      : Caché de archivos (= File-backed pages)

  available  : Memoria libre (= Pages free + throttled, sin speculative)



Identidad clave (capa Detail = capa vm_stat):

  app + purgeable + cache ≈ active + inactive + spec
:::

::: tip
【Herramientas relacionadas】Análisis a nivel de proceso: x btop, x btm, x ps; Datos en bruto: m mem, vm_stat
:::


## Ejemplos

Mostrar el uso de la memoria (legible por humanos)

```sh
x free
```

Salida en formato CSV (una sola línea, para procesar)

```sh
x free --csv
```

Salida en formato TSV sin encabezado

```sh
x free --tsv --no-header
```

Actualizar cada 2 segundos

```sh
x free -s 2
```

Actualizar cada segundo, 10 veces

```sh
x free -s 1 -c 10
```

Mostrar resumen de memoria + los 5 procesos con más memoria

```sh
x free --top 5
```

Sin agrupación, mostrar cada proceso por separado

```sh
x free --group none
```

Agrupar por nombre de proceso

```sh
x free --group cmd
```

Mostrar todos los procesos (sin límite)

```sh
x free --top all
```

Mostrar solo los procesos cuyo nombre coincide con chrome

```sh
x free --filter chrome
```

Coincidir varias palabras clave, mostrar todo

```sh
x free --filter "chrome|node" --top all
```

Modo preciso, deduplicación de memoria entre procesos para grupos multiproceso (macOS, más lento pero exacto)

```sh
x free --precise
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x free run](/es/mod/free/run.md) | Mostrar el uso de la memoria |
| [x free top](/es/mod/free/top.md) | Mostrar los procesos con más memoria (equivalente a --top) |
