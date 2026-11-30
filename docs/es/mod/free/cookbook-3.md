---
url: /es/mod/free/cookbook-3.md
---

# Modelo de memoria de Linux e interpretación de x free

## La verdad sobre las estadísticas de memoria de Linux

El kernel de Linux adopta una estrategia de **caché oportunista**: usa la memoria libre para cachear datos de archivos siempre que puede y libera la caché de inmediato cuando las aplicaciones necesitan memoria.

`x free` lee `/proc/meminfo` para ofrecer una visión general de la memoria:

```
              total       used        free   shared  buff/cache   available
Mem:          31Gi        25Gi       2.1Gi    1.2Gi       4.2Gi        5.8Gi
Swap:         3.0Gi       2.5Gi      471Mi
```

## Significado de los campos

| Campo | Origen | Descripción |
|-------|--------|-------------|
| **total** | MemTotal | Memoria física total |
| **used** | MemTotal - MemFree | Memoria usada (incluye la caché) |
| **free** | MemFree | Memoria completamente libre |
| **shared** | Shmem | Memoria compartida (tmpfs, etc.) |
| **buff/cache** | Buffers + Cached | Caché de archivos y búferes |
| **available** | MemAvailable | Memoria disponible estimada por el kernel |

**La clave**: un `used` alto no significa que la memoria escasee, porque `buff/cache` se puede recuperar en cualquier momento.

## Identidades

```
total = used + free
used  = Aplicaciones + datos del kernel + buff/cache
available ≈ free + buff/cache recuperable
```

`available` es un valor estimado por el kernel y suele ser menor que `free + buff/cache`, porque parte de la caché son páginas de archivo activas que no se pueden descartar de inmediato.

## Diferencias con la versión de macOS

La versión de macOS usa una **vista de doble capa Detail/vm_stat** para gestionar la compleja compresión de memoria, mientras que la versión de Linux mantiene un **formato estándar de una sola capa**:

- Linux no tiene mecanismo de compresión de memoria (no hay columna compressed)
- El `buff/cache` de Linux equivale a `cache + purgeable` de macOS
- Linux usa el formato estándar del comando `free`, lo que facilita la migración

## Código de color

| Elemento | Color | Significado |
|----------|-------|-------------|
| Etiqueta **Mem:/Swap:** | Cian | Identificador de memoria |
| **used** | Cambia según el uso | >80 % rojo, 50-80 % amarillo, <50 % verde |
| **free/available** | Cambia según la disponibilidad | Verde si es suficiente, rojo si va justa |
| **buff/cache** | Verde | Caché recuperable |

Los colores indican el nivel de presión de memoria, no la recuperabilidad absoluta.

## Cuándo preocuparse

| Escenario | Criterio | Sugerencia |
|-----------|----------|------------|
| 🟢 **Saludable** | `available` > 20 % del total | No hace falta actuar |
| 🟡 **Atención** | `available` < 10 % del total | Vigila la tendencia |
| 🔴 **Peligro** | `available` < 5 % del total | Cierra aplicaciones o añade memoria |

**Uso de swap**: un uso reducido es normal, por encima del 80 % indica una escasez grave de memoria.
