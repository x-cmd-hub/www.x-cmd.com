---
url: /es/mod/free/cookbook-4.md
---

# Kit de análisis de memoria de macOS | Cadena de herramientas completa, del sistema al proceso

`x free` ofrece un resumen claro de la memoria a nivel de sistema, pero x-cmd incluye un conjunto de herramientas profesionales para análisis más profundos y detallados. Esta guía te ayuda a elegir la herramienta adecuada para cada necesidad, del análisis a nivel de sistema al de nivel de proceso.

## Matriz de posicionamiento de herramientas

| Herramienta | Posicionamiento | Ideal para | Interactiva |
|--------------|----------------|-----------|-------------|
| **x free** | Resumen del sistema | Comprender de un vistazo el estado general de la memoria | No |
| **x btop** | Detalle de un proceso | Examinar el uso de memoria de un proceso concreto | Sí |
| **x btm** | Estadísticas del árbol de procesos | Ver la memoria agrupada de procesos padre e hijo | Sí |
| **x ps** | Consulta rápida | Comprobar la memoria de procesos desde la línea de comandos | No |
| **m mem** | Nivel bajo, datos en bruto | Ver todos los contadores de vm_statistics64 | No |

## x free: primera opción para el resumen del sistema

Ya lo vimos en detalle; sus características son:
- La arquitectura de doble capa (Detail + vm_stat) ayuda a entender el reparto de la memoria
- El código de color permite distinguir al instante la memoria recuperable de la que no lo es
- Ideal como **primer paso** del análisis

```bash
# Comprobación rápida
x free

# Salida CSV para scripts
x free --csv

# Monitorización continua
x free -s 2
```

## x btop: la potencia para el análisis a nivel de proceso

`x btop` es el monitor de recursos más completo, especialmente útil para **identificar qué proceso concreto está consumiendo la memoria**.

### Arranque rápido (vista centrada en procesos)

```bash
x btop -p 1
```

El parámetro `-p 1` arranca directamente en la vista centrada en procesos y muestra:
- RSS (Resident Set Size) de cada proceso
- VMS (Virtual Memory Size) de cada proceso
- Gráficos de tendencia de la memoria en tiempo real

### Operaciones principales

| Atajo | Función | Escenario de análisis de memoria |
|-------|---------|-------------------------------|
| `m` | Ordenar por memoria | Encontrar rápido a los que más memoria consumen |
| `/` | Filtro de búsqueda | Escribe 'chrome' para ver los procesos de Chrome |
| `p` | Preset siguiente | Cambiar el diseño de la vista |
| `Shift+p` | Preset anterior | Cambiar el diseño de la vista |
| `?` | Panel de ayuda | Ver todos los atajos |
| `q` | Salir | |

### 4 vistas predefinidas

```bash
x btop -p 0  # Por defecto: visualización equilibrada de todos los recursos
x btop -p 1  # Centrada en procesos: la mayor área para la lista de procesos (recomendada para analizar memoria)
x btop -p 2  # Centrada en CPU: la mayor área para los gráficos de CPU
x btop -p 3  # Centrada en red: la mayor área para el tráfico de red
```

## x btm: estadísticas agregadas del árbol de procesos

`x btm` es parecido a `x btop`, pero ofrece una **vista de árbol de procesos**, ideal para analizar las **relaciones entre procesos padre e hijo**.

### Función clave: Tree Mode

Pulsa `t` para alternar el modo árbol, que muestra los procesos en jerarquía padre-hijo:

```
chrome (parent)
├── chrome Helper (GPU)      234 MiB
├── chrome Helper (Renderer) 189 MiB
├── chrome Helper (Renderer) 156 MiB
├── chrome Helper (Plugin)    89 MiB
└── ...
```

**Ventaja**: ves el **consumo total de memoria** de Chrome con todos sus procesos hijos, en lugar de procesos individuales repartidos por aquí y por allá.

### Casos de uso

- Analizar el consumo total de memoria de navegadores (Chrome/Safari)
- Analizar el consumo conjunto de un IDE (VS Code) y sus procesos de complemento
- Analizar la memoria de grupos de procesos en arquitecturas de microservicios

## x ps: consulta rápida y ligera

Cuando no quieras lanzar una interfaz interactiva y solo quieras un **vistazo rápido desde la línea de comandos** a la memoria de los procesos:

```bash
# Mostrar los 10 procesos principales ordenados por memoria
x ps -m | head -10

# Ver un proceso concreto
x ps -p chrome

# Formato conciso
x ps --no-header -o pid,comm,rss
```

**Características**:
- Arranque instantáneo (sin inicialización de interfaz)
- Adecuado para invocar desde scripts
- Combínalo con `watch` para una monitorización sencilla: `watch -n 2 'x ps -m | head -5'`

## m mem: el especialista en datos de bajo nivel

`m mem` muestra todos los campos de la estructura **vm_statistics64**, los datos en bruto del nivel más bajo.

```bash
m mem
```

Salida de ejemplo:
```
Size Per Page                 :       16384 (       16.000 KB )
Pages free                    :      131234 (        2.001 GB )
Pages active                  :      599703 (        9.145 GB )
Pages inactive                :      595135 (        9.078 GB )
Pages speculative             :         254 (        3.969 MB )
...
```

**Casos de uso**:
- Referencia de datos en bruto al depurar problemas de memoria
- Verificar la lógica de cálculo de `x free`
- Obtener estadísticas precisas a nivel de página

**Nota**: la salida son números en bruto y requiere que interpretes y calcules tú mismo.

## Flujo de trabajo con combinaciones de herramientas

### Escenario 1: descubrir que falta memoria

```bash
# 1. Empieza por el resumen del sistema (confirma que la memoria va realmente justa)
x free

# 2. Encuentra los procesos que consumen más memoria
x btop -p 1
# Pulsa 'm' para ordenar y ver quién está consumiendo

# 3. Si es una app con varios procesos, como un navegador, usa btm para el total
x btm
# Pulsa 't' para entrar en modo árbol
```

### Escenario 2: automatización con scripts

```bash
# Obtén el estado de la memoria del sistema (formato CSV para scripts)
x free --csv --no-header

# Obtén la memoria de los procesos (top 5)
x ps -m | head -5
```

### Escenario 3: depuración a fondo

```bash
# Mira varias fuentes de datos a la vez
x free &      # Terminal 1: resumen
x btop -p 1   # Terminal 2: detalle de procesos
m mem         # Terminal 3: referencia de datos en bruto
```

## Guía de selección

| Tu necesidad | Herramienta recomendada | Motivo |
|--------------|-------------------------|--------|
| Comprobar rápidamente si la memoria es suficiente | `x free` | La más concisa, con alta densidad de información |
| Averiguar qué proceso usa la memoria | `x btop -p 1` | Ordenar por memoria es lo más intuitivo |
| Ver la memoria total de Chrome/VS Code | `x btm` | Estadísticas agregadas del modo árbol |
| Extraer datos de memoria en scripts | `x free --csv` / `x ps` | No interactiva, con formato de salida estable |
| Depurar problemas de memoria | `m mem` | Datos en bruto del nivel más bajo |

## Resumen

x-cmd ofrece una cadena de herramientas de análisis de memoria **progresiva y por capas**:

1. **x free** - Responde «a dónde fue la memoria» a nivel de sistema
2. **x btop/x btm** - Responde «quién está usando la memoria» a nivel de proceso
3. **x ps** - Consulta rápida y ligera
4. **m mem** - Modo especialista en datos en bruto

Elige la herramienta adecuada para tu escenario y localizarás y resolverás los problemas de memoria con eficacia.
