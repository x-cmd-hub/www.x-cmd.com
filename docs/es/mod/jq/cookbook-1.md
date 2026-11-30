---
url: /es/mod/jq/cookbook-1.md
---

# x jq (1): Herramienta interactiva para explorar datos JSON

## 1. Introducción: desafíos y soluciones para procesar datos JSON

En el desarrollo de software actual, JSON (JavaScript Object Notation) se ha convertido en el estándar de facto para el intercambio de datos. Sin embargo, procesar directamente grandes cantidades de datos JSON puede ser muy tedioso, especialmente en entornos de línea de comandos. `jq` es una potente herramienta de línea de comandos para procesar JSON que te permite consultar, transformar y filtrar datos JSON con un DSL (lenguaje de dominio específico) con estilo de programación funcional.

Aunque `jq` es potente, su sintaxis imperativa y sus expresiones complejas pueden representar una curva de aprendizaje para quien empieza. Para solventarlo, el sitio web [jqplay.org](https://jqplay.org) y la solución de línea de comandos [jqp](https://x-cmd.com/install/jqp) ofrecen formas interactivas de explorar jq.

::: tip
x-cmd ofrece una solución de exploración JSON interactiva más potente
El `x jq r` de este artículo es una herramienta interactiva de exploración de datos JSON que x-cmd ofrece sobre `fzf`, con una experiencia de procesamiento de datos JSON más intuitiva y eficiente.
:::

## 2. Funciones principales y ventajas de `x jq r`

El objetivo central de `x jq r` es hacer la exploración de datos JSON más simple, rápida y eficiente. Lo consigue mediante estas funciones clave:

:::: ul
:::li Exploración interactiva
Sáltate el ciclo de editar y ejecutar: escribe o cambia expresiones `jq` en `x jq r` y verás la salida al instante, lo que acelera el aprendizaje y la depuración.
:::
:::li Vista previa en YAML
JSON es universal, pero no siempre resulta fácil de leer de un vistazo. `x jq r` muestra los resultados como YAML mediante `yq`; los datos anidados suelen leerse más rápido así.
:::
:::li Gestión de dependencias
No necesitas instalar `jq`, `yq` ni `fzf` de antemano. `x-cmd` los prepara cuando hace falta y mantiene la instalación ligera.
:::
:::li Búsqueda difusa y filtrado
`fzf` te ayuda a saltar a campos o valores dentro del JSON sin tener que filtrar a mano.
:::
::::

## 3. El flujo de trabajo de `x jq r`: explorar los datos JSON paso a paso

El flujo de trabajo de `x jq r` es muy simple e intuitivo:

1. **Entrada de datos:** Pasa los datos JSON al comando `x jq r` a través de una tubería.

   ```bash
   x docker image ls --json | x jq r
   ```

   Este comando pasa la salida JSON de `x docker image ls` como entrada a `x jq r`.

2. **Entrada de expresiones:** `x jq r` lanza la interfaz de `fzf`. En ella puedes escribir expresiones `jq`.

3. **Vista previa en tiempo real:** Mientras escribes expresiones `jq`, `x jq r` las ejecuta al momento. Las expresiones válidas se muestran como YAML en `fzf`; las inválidas muestran mensajes de error. Esa respuesta te ayuda a entender las expresiones y corregir los fallos rápido.

4. **Salida e impresión:** Pulsa `Enter` para salir de `fzf`. La expresión `jq` final se imprime en la terminal para que puedas reutilizarla en otros comandos o scripts.

## 4. Ejemplo: de la lista de imágenes Docker a extraer atributos concretos

Veamos el uso de `x jq r` con un ejemplo concreto:

### 4.1. Obtén la lista de imágenes Docker

Primero, usa el comando `x docker image ls --json` para obtener la lista JSON de las imágenes Docker.

```bash
x docker image ls --json
```

Este comando devuelve un array JSON con información de todas las imágenes Docker.

### 4.2. Explora los datos con `x jq r`

Pasa los datos JSON a `x jq r` mediante una tubería:

```bash
x docker image ls --json | x jq r
```

Esto lanza la interfaz de `fzf` y muestra los datos JSON de las imágenes Docker.

### 4.3. Explora la estructura del JSON

:::: ul
:::li `.` (raíz)
Escribe `.` en `fzf` para ver el documento JSON completo y captar la forma del nivel superior.
:::
:::li `.[]` (elementos del array)
Escribe `.[]` para recorrer los elementos del array; la interfaz los va mostrando uno a uno.
:::
::::

### 4.4. Extrae atributos concretos

:::: ul
:::li `.[] | .RepoTags` (tubería)
`.` lee campos; `|` encadena pasos. Esta expresión lista los `RepoTags` de cada imagen.
:::
:::li `.[] | .RepoTags[0]` (índice)
Toma el índice `0` de `RepoTags` para mostrar el primer tag de cada imagen.
:::
::::

### 4.5. Vista previa en tiempo real y ajuste

Mientras escribes expresiones `jq`, `x jq r` muestra los resultados en tiempo real, así que ves el efecto de cada expresión al instante. Si el resultado no es el esperado, puedes modificar las expresiones en cualquier momento hasta dar con el resultado correcto.

## 5. Resumen de ventajas: ¿por qué elegir `x jq r`?

:::: ul
:::li Fácil de empezar
La respuesta interactiva reduce la curva de aprendizaje de `jq` para quien llega nuevo.
:::
:::li Depuración más rápida
Ves los resultados mientras escribes, así que los problemas del JSON afloran sin repetir comandos de más.
:::
:::li Sin instalaciones manuales
`x-cmd` trae `jq` / `yq` / `fzf` cuando hacen falta, en vez de que tengas que montar tú las versiones.
:::
:::li YAML se lee mejor
Las estructuras anidadas suelen leerse más rápido en YAML que en JSON puro.
:::
::::

## 6. Para seguir: otras herramientas interactivas del ecosistema x-cmd

`x-cmd` también ofrece herramientas de exploración interactiva basadas en `fzf` para `yq`, `find`, `rg` y otros comandos. Todas comparten la misma filosofía: simplificar el trabajo en la línea de comandos y mejorar la experiencia. Ejemplos:

- **`x yq r`:** Exploración interactiva de YAML, en el mismo espíritu que `x jq r`, para datos YAML.
- **`x find r`:** Búsqueda interactiva de archivos, sobre `find` y `fzf`.
- **`x rg r`:** Búsqueda interactiva de código, sobre `ripgrep` y `fzf`.

## 7. Extensión: x-cmd instala automáticamente las dependencias jq, yq y fzf que hacen falta

:::: ul
:::li Prefiere los binarios locales
Si `jq`, `yq` y `fzf` ya están instalados, `x jq` los usa primero.
:::
:::li Alternativa: x-cmd pkg
Cuando faltan los binarios, `x-cmd` descarga las compilaciones de su canal pkg gestionado y las ejecuta.
:::
:::li Por defecto: sin instalación en todo el sistema
Fuera de entornos como Termux, `x-cmd` evita por defecto soltar herramientas en rutas del sistema o modificar el entorno global. Fija una instalación con `x env use jq` o elige una receta con `x i jq`.
:::
:::li Desde v0.6.0: gestores de paquetes del sistema
Puedes recurrir a la instalación bajo demanda a través del gestor de paquetes del sistema (Termux, iSH, Linux en contenedores, Homebrew, etc.). Esa vía necesita permiso para instalar software.
:::
::::

::: warning
**Nota sobre permisos:** El modo de instalación con el gestor de paquetes del sistema exige que el usuario actual tenga permiso directo para instalar software.
:::
