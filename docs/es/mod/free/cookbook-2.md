---
url: /es/mod/free/cookbook-2.md
---

# Modelo de memoria de macOS a fondo | Filosofía de diseño de x free

## ¿Por qué es tan compleja la memoria de macOS?

Si has usado alguna vez el comando `free` de Linux y luego has mirado el `vm_stat` de macOS, seguro que te has quedado con la duda: ¿por qué son tan desordenadas las estadísticas de memoria de macOS? `wired`, `active`, `inactive`, `speculative`, `throttled`, `purgeable`, `occupied`... son términos que abruman.

**La causa raíz es que macOS adopta mecanismos complejos de compresión de memoria y de caché por capas.**

Linux usa una estrategia simple de Swap (intercambio a disco), mientras que macOS, para equilibrar el rendimiento y la vida útil del SSD, introdujo el Memory Compressor: comprime las páginas de memoria inactiva y las mantiene en memoria en lugar de escribirlas directamente en el disco.

## Idea central: el modelo de identidades de x-cmd

**Primero, una advertencia: esto no es un modelo de la documentación oficial de macOS, es un marco original de comprensión de la memoria creado por el equipo de x-cmd.**

Ante las complejas estadísticas de memoria de macOS definimos una **identidad concisa**:

```
app + purgeable + cache = active + inactive + spec
```

El significado profundo de esta ecuación:
- **Capa Detail (izquierda)**: entender la memoria por **finalidad** — datos de aplicaciones, caché descartable, caché de archivos
- **Capa vm_stat (derecha)**: entender la memoria por **estado** — páginas activas, páginas inactivas, páginas especulativas

**¿Por qué importa esta identidad?**

Establece un **mapeo matemático** entre las dos perspectivas. Puedes entender «para qué se usa mi memoria» en la capa Detail (aplicación, caché, recuperable) y al mismo tiempo saber a qué estados físicos de la capa vm_stat corresponden.

**El valor de este modelo**:
- **Evita la sobrecarga de información**: simplifica los más de 10 campos de vm_stat a 6 conceptos
- **Conserva la idea central**: qué memoria son datos del usuario, cuál es recuperable y cuál está reservada por el sistema
- **Verificabilidad**: aunque hay un error estadístico del 1-2 %, la identidad se cumple en lo esencial, lo que demuestra que el modelo es fiable

## Capa Detail y capa vm_stat: doble representación de la memoria

El diseño central de `x free` es la **vista de doble capa**:

```
Detail layer (conceptual view): wired  compressed  app  purgeable  cache  available
                                      ↓         ↓      ↓        ↓       ↓         ↓
vm_stat layer (raw counters): wired   occupied    -        -       -   spec+throt+free
```

### Capa Detail: vista conceptual orientada al usuario

Esta capa responde a **«para qué se usa la memoria»**:

| Campo | Significado | Metáfora de UI |
|-------|-------------|----------------|
| **wired** | Memoria reservada por el kernel (Pages wired down) | 🔴 **Rojo** - Completamente bloqueada, no se puede recuperar |
| **compressed** | Datos comprimidos | 🔴 **Rojo** - Ocupada, aunque comprimida sigue bloqueada |
| **app** | Conjunto de trabajo de la aplicación | 🔴 **Rojo** - Memoria de apps en uso activo |
| **purgeable** | Caché descartable | 🟢 **Verde** + **Subrayado** - Marca de recuperable |
| **cache** | Caché de archivos | 🟢 **Verde** + **Subrayado** - Marca de recuperable |
| **available** | Asignable de inmediato | 🟢 **Verde** - Verdadera «libre» |

**Significado del código de color**:
- 🔴 **Rojo = Ocupada en este momento**: memoria que el sistema o las aplicaciones están usando ahora
- 🟢 **Verde = Libre o con alta probabilidad de recuperarse**: `purgeable`, `cache`, `available` y `free/spec/throt` de la capa vm_stat
- **Subrayado = Relación de suma**: `purgeable + cache + app = active + inactive`

**Nota sobre el color de app**:
En teoría parte de la memoria de las apps (inactive) puede comprimirse o intercambiarse, pero no podemos distinguir con precisión la app activa/inactiva (los errores de estimación pueden hacer que no cuadre con el total). Para ser conservador, `app` se marca en rojo y **no cuenta en `reusable`**. Solo `purgeable` y `cache`, claramente recuperables, se cuentan como reutilizables.

### Capa vm_stat: vista de contadores en bruto

Esta capa muestra los **contadores en bruto del comando vm_stat**:

| Campo | Pages correspondientes | Descripción |
|-------|------------------------|-------------|
| **wired** | Pages wired down | Igual que en la capa Detail |
| **compressed** | Pages occupied by compressor | Páginas físicas ocupadas por el compresor |
| **active** | Pages active | Páginas anónimas activas recientemente |
| **inactive** | Pages inactive | Páginas inactivas pero no comprimidas |
| **free** | Pages free | Completamente libres |
| **spec** | Pages speculative | Páginas preasignadas |
| **throt** | Pages throttled | Páginas limitadas (restricciones de apps en segundo plano) |

### Referencia de campos de la capa Detail

| Campo | Cálculo | Descripción detallada |
|-------|---------|----------------------|
| **hardware** | `hw.memsize - hw.memsize_usable` | **Memoria reservada por el hardware**. Usada de forma permanente por firmware, GPU, EFI, etc. El sistema operativo no puede gestionarla ni usarla. En Mac de 128GiB suele reservarse ~1.8-1.9 GiB |
| **wired** | `Pages wired down` | **Memoria reservada por el kernel**. Incluye código del kernel, drivers, estructuras críticas y memoria bloqueada con `mlock()`. **No se puede intercambiar ni comprimir**. Bajo presión de memoria, es la única parte completamente no recuperable |
| **compressed** | `Pages occupied by compressor` | **Tamaño de los datos comprimidos**. Páginas físicas ocupadas por el compresor de memoria. Aunque comprimida sigue ocupada, no puede usarse para otros fines |
| **app** | `Anonymous pages - Pages purgeable` | **Conjunto de trabajo de la aplicación**. Memoria anónima realmente usada por las apps (sin la parte descartable). Se marca en rojo porque no se puede distinguir con precisión la parte recuperable |
| **purgeable** | `Pages purgeable` | **Caché descartable**. Memoria marcada como descartable por las apps que se puede purgar o intercambiar bajo presión. Cuenta como memoria recuperable |
| **cache** | `File-backed pages` | **Caché de archivos**. Páginas de memoria mapeadas desde archivos, que se pueden recuperar. Cuenta como memoria recuperable |
| **available** | `Pages free + Pages throttled` | **Asignable de inmediato**. Memoria realmente libre (sin la especulativa). Memoria que el sistema puede asignar enseguida a nuevas peticiones |

**¿Por qué `purgeable`/`cache` de la capa Detail no tienen correspondencia directa en la capa vm_stat?**

Porque están dispersos en `active/inactive`: la memoria descartable de macOS es una **marca**, no un tipo de página independiente. `vm_stat` ve estados físicos de página, mientras que `purgeable` es un atributo lógico.

## Identidades: expresión matemática de la consistencia de los datos

```
total ≈ wired + compressed + app + purgeable + cache + available
available = free + spec + throt
app + purgeable + cache = active + inactive  (Suma de la capa Detail = suma de la capa vm_stat)
```

La última línea es el significado profundo del subrayado en `x free`: **establecer el mapeo entre la capa Detail y la capa vm_stat mediante alineación visual e identidad matemática**.

## Filosofía de diseño: ¿por qué estos conceptos?

### 1. Posicionamiento: la capa intermedia

`x free` se posiciona como: **más profesional que la GUI (Activity Monitor), más fácil que vm_stat**.

| Herramienta | Características | Problema |
|-------------|-----------------|----------|
| Activity Monitor | Demasiado simplificado (solo App/Wired/Compressed/Used) | Información insuficiente, no se entiende el reparto de memoria |
| vm_stat | Demasiado a bajo nivel (recuentos brutos de páginas) | Difícil de entender, conceptos abstractos |
| **x free** | Capa intermedia — profesional pero comprensible | ✅ Equilibrio entre profesionalidad y legibilidad |

### 2. Nomenclatura anclada a vm_stat

Principio de nombres: **usar directamente la terminología de vm_stat, evitar introducir conceptos innecesarios**.

| Campo de x free | Origen | ¿Por qué no crear términos nuevos? |
|-----------------|--------|----------------------------------|
| `wired` | `Pages wired down` | Uso directo, puedes contrastarlo con vm_stat |
| `compressed` | `Pages occupied by compressor` | Uso directo, claro y explícito |
| `free` | `Pages free` | Uso directo, coherente con el sistema |
| `spec` | `Pages speculative` | Abreviatura, pero reconocible |

**Términos evitados a propósito**:
- Nada de los conceptos `buff/cache` o `shared` de Linux (evita confusiones entre plataformas)
- Ningún sistema de terminología nuevo desligado de vm_stat (mantiene la comparabilidad)

### 3. La capa Detail introduce unos pocos conceptos intuitivos

Sobre la base de vm_stat solo se introducen 3 conceptos nuevos:

| Concepto nuevo | Significado | Motivo de la introducción |
|----------------|-------------|---------------------------|
| **reusable** | Memoria recuperable (purgeable + cache + available) | Evita la confusión con `free` de vm_stat y `available` de Detail |
| **app** | Conjunto de trabajo de la aplicación (Anonymous - purgeable) | Más intuitivo que `anonymous`, evita el concepto `anon` de Linux |
| **cache** | Caché de archivos (File-backed pages) | Intuitivo, parecido a Linux pero con otra implementación |

**¿Por qué no introducir más conceptos?**
- Cada concepto nuevo añade carga cognitiva
- El objetivo es encontrar el equilibrio entre «comprenderlo todo» y «comprenderlo con facilidad»

### 4. El valor de las identidades (igualdades aproximadas)

**Pregunta**: ¿Por qué se permite una desviación del 1-2 % en lugar de una igualdad exacta?

**Respuesta**:
1. **Realidad física**: `vm_stat` no es una instantánea atómica, los contadores se recogen en instantes distintos
2. **Dinámica del kernel**: el kernel puede estar asignando o recuperando memoria durante la recolección
3. **Valor del modelo**: a pesar de la aproximación, las identidades ayudan a construir un **modelo conceptual completo de la memoria**

```
app + purgeable + cache ≈ active + inactive + spec
```

Esta identidad aproximada, a través de **pistas visuales de subrayado**, ayuda a entender: **la misma memoria física, representaciones distintas en diferentes capas de abstracción**.

**Compromisos de diseño**:
- Precisión vs Comprensibilidad: nos quedamos con la segunda
- Completitud vs Simplicidad: se consigue ambas mediante las capas (Mem/Detail/vm_stat)

### Resumen de los principios de diseño

```
┌─────────────────────────────────────────────────────────┐
│  Principios de diseño de x free                         │
├─────────────────────────────────────────────────────────┤
│  1. Capa intermedia: Profesional < x free < Bajo nivel  │
│  2. Anclaje de nombres: Terminología directa de vm_stat │
│  3. Pocos conceptos: Solo 3 conceptos nuevos necesarios │
│  4. La aproximación vale: Modelo conceptual > precisión │
│  5. Metáfora visual: Color + subrayado = máxima densidad│
└─────────────────────────────────────────────────────────┘
```

### Evolución del diseño: del fallo de la identidad a la columna hardware

**Esto no es un error, es la historia de un recorrido de diseño.**

En las primeras versiones de `x free` nos apoyábamos en una identidad central para validar la corrección de los datos:
```
app + purgeable + cache = active + inactive
```

En un **Mac de 32GiB** la ecuación parecía «cumplirse en lo esencial»: la desviación era de solo unos cientos de MiB, dentro del rango aceptable. Lo atribuíamos a diferencias de temporización o a la asignación dinámica del kernel.

Pero al desplegar el código en un **Mac de 128GiB**, el problema se hizo evidente:
- Los contadores de `vm_stat` sumaban solo **~126GiB**
- **Faltaban 1.9GiB enteros** (¡no unos cientos de MiB!)
- Si esto fuera un error estadístico, la tasa sería del **1.5 %**, totalmente inaceptable

**La investigación**:
1. **Sospecha de error de cálculo**: revisados los scripts AWK, se confirmó que no había desbordamientos ni problemas de redondeo
2. **Sospecha de omisión en vm_stat**: se comparó `vm_stat` con `sysctl hw.memsize` y se confirmó que este último sí es 128GiB
3. **Hallazgo clave**: `sysctl hw.memsize_usable` devuelve **126.1GiB**
4. **La verdad**: `hw.memsize - hw.memsize_usable = 1.9GiB`, exactamente la cantidad que faltaba

**¿Qué es la memoria reservada por el hardware?**
```
hw.memsize          : 128.0 GiB  (Memoria total del hardware)
hw.memsize_usable   : 126.1 GiB  (Memoria usable por el SO)
hardware reserved   :   1.9 GiB  (Uso de firmware/GPU/EFI)
```

**¿Dónde se ha ido esa memoria?**
- **Código del firmware**: regiones reservadas por EFI/UEFI que se cargan al arrancar
- **Mapeo de memoria de la GPU**: regiones de mapeo reservadas para GPUs integradas o discretas
- **Áreas de gestión del sistema**: Secure Enclave y otras regiones de seguridad en Apple Silicon
- **Sobrecoste de alineación**: costes de alineación en la gestión de memoria con páginas grandes

**¿Por qué no era evidente en máquinas de 32GiB?**
- Las máquinas de 32GiB reservan unos **0.8GiB** (2.5 %)
- Las máquinas de 128GiB reservan unos **1.9GiB** (1.5 %)
- Porcentajes similares, pero valores absolutos muy distintos (0.8 frente a 1.9)
- En 32GiB, 0.8GiB era fácil de descartar como «overhead del kernel»

**Decisión de diseño: añadir la columna hardware**

Este descubrimiento nos llevó a añadir la columna `hardware` a la UI:
- **Color**: Rojo apagado — indica «ocupada permanentemente, el SO no puede gestionarla»
- **Posición**: la columna más a la izquierda — indica «se descuenta primero del total»
- **Propósito**: explicar por qué `vm_stat` no puede ver toda la memoria

Esta es la filosofía de diseño de `x free`: **no ocultar la complejidad, sino presentarla con claridad**.

## wired: memoria especial del kernel

**Naturaleza especial de la memoria wired**:

| Tipo | ¿Puede hacer swap? | ¿Puede comprimirse? | Descripción |
|------|---------------------|----------------------|-------------|
| **wired** | ❌ **NO** | ❌ **NO** | **Bloqueada por el kernel, totalmente no recuperable** |
| compressed | ❌ NO | ✅ Ya comprimida | Ya comprimida en memoria |
| app | ⚠️ Parcialmente | ✅ Parcialmente | La parte inactive es recuperable, pero no se puede distinguir con precisión |
| purgeable | ✅ Sí | ✅ Sí | Se puede descartar en cualquier momento |
| cache | ✅ Sí | ✅ Sí | Caché de archivos |
| available | N/D | N/D | Ya estaba libre |

**Nota sobre el color**: el rojo solo indica «ocupada en este momento», no totalmente no recuperable. Ahora bien, `wired` es de hecho el único tipo totalmente no recuperable, mientras que `app` se marca en rojo y no cuenta en `reusable` por la imposibilidad de estimar con precisión su parte recuperable.

## Filosofía de diseño de la UI

El diseño de la interfaz de `x free` sigue el principio de **«estratificación cognitiva»**:

1. **Primera fila Mem/Swap**: la visión más alta, responde a «¿hay memoria suficiente?»
2. **Capa Detail**: abstracción conceptual, responde a «¿para qué se usa la memoria?»
3. **Capa vm_stat**: detalles en bruto, responde a «¿cómo se cuenta exactamente a bajo nivel?»

**Significado de la indentación y las líneas en blanco**:
- Indentación de 2 columnas: empuja el contenido desde el inicio de línea y forma visualmente un bloque de lectura unificado
- Separación con líneas en blanco: en el modo repetido `-c` deja huecos visuales suficientes entre cada salida

**Subrayado en lugar de video inverso**:
- El video inverso es demasiado brusco y roba la atención
- El subrayado insinúa con suavidad «esto es un grupo con relaciones matemáticas»

## De vm_stat a Detail: recodificación de la información

Salida en bruto de `vm_stat`:
```
Pages wired down: 823142
Pages occupied by compressor: 456789
Pages active: 1234567
Pages inactive: 987654
Pages speculative: 12345
Pages throttled: 0
Pages free: 567890
```

Tras la recodificación de `x free`:
```
wired  compressed  app       purgeable  cache   available
3.2 Gi  10.4 Gi     10.7 Gi   341 Mi     5.5 Gi  837.5 Mi
```

**El valor de la recodificación**:
- De «recuentos de páginas» a «unidades legibles por humanos»
- De «estados brutos» a «finalidades conceptuales»
- De «números aislados» a «sistemas codificados por color»

Esta es la filosofía de diseño de `x free`: **hacer que el complejo modelo de memoria de macOS sea comprendible, deducible y accionable**.
