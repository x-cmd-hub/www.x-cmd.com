---
url: /es/mod/docker/cookbook-1.md
---

# Guía de uso de x docker: interacción en la terminal + GUI, gestión de contenedores completa y eficiente

En los flujos de trabajo modernos de desarrollo y operaciones, Docker es uno de los componentes clave de la infraestructura. Para mejorar la eficiencia y la legibilidad del trabajo diario, el comando `x docker` envuelve los comandos nativos de Docker y ofrece una experiencia de usuario más unificada, interactiva y adaptable a distintos escenarios.

Esta guía detalla cuatro comandos esenciales de `x docker`:

* `x docker ps`: listar los contenedores en ejecución
* `x docker images`: ver las imágenes descargadas
* `x docker fz`: filtrar y operar contenedores o imágenes desde una interfaz interactiva
* `x docker lz`: supervisar el estado de los contenedores y la salida de logs en una vista estructurada

Junto con los escenarios aplicables, las funciones de interacción y la filosofía de diseño, esto te ayuda a ganar eficiencia y reducir costes en la gestión diaria de contenedores Docker: te sirve tanto si eres desarrollador, tester o personal de operaciones.

Para reducir la entrada repetitiva y mejorar la eficiencia, `x docker` ofrece el alias predeterminado `xd` y soporte de completado de comandos. Pulsa Tab en la terminal interactiva para completar subcomandos y parámetros rápidamente y así no tener que memorizarlos. En los ejemplos siguientes usaremos el alias abreviado `xd` para que entiendas de forma más intuitiva el papel de cada comando y cómo se coordinan.

## 1. Comandos de consulta de información: `xd ps` y `xd images`

Estos dos comandos son las operaciones básicas más usadas por quienes trabajan con Docker. En `x docker` no solo conservan su semántica original, sino que además cambian automáticamente la forma de mostrar los resultados según el entorno del terminal: si el terminal admite una interfaz interactiva (como una TTY), la información de contenedores o imágenes se muestra en forma de TUI; en scripts o entornos de texto plano, se recurre automáticamente a una salida CLI estructurada, compatible con tareas automatizadas.

### `xd ps`

![1](/es/image/mod/docker.1_1.webp)

Función: lista los contenedores que se están ejecutando en el sistema.

Características (modo interactivo):

* Permite desplazarse arriba y abajo para recorrer la lista de contenedores;
* Muestra información clave como nombre del contenedor, imagen, estado y puertos;
* Búsqueda difusa rápida para entrar en la vista de detalle del contenedor;
* Abre un menú de operaciones para ejecutar exec, stop, inspect y otras acciones.

### `xd images`

![2](/es/image/mod/docker.1_2.webp)

Función: lista todas las imágenes Docker locales del host actual.

Características (modo interactivo):

* ID de imagen, repositorio, tag y tamaño de un vistazo;
* Permite buscar rápido y comparar tamaños y versiones de las imágenes;
* Permite entrar en la vista de detalle de la imagen o en el menú de operaciones para ejecutar delete, run y otras acciones.

### Ejemplos de escenarios

* Cuando necesitas localizar rápido el estado de un contenedor de servicio;
* Antes de una limpieza por lotes de imágenes sin usar, para revisar qué se va a borrar;
* Mantener un comportamiento de salida constante en CI/CD, depuración remota y otros entornos sin interfaz.

Este mecanismo de adaptación automática refleja uno de los conceptos centrales de `x docker`: **cambiar automáticamente entre el modo interactivo y el de texto plano según el entorno, equilibrando la operación humana con la automatización por scripts.**

## 2. Comando interactivo principal: `xd fz`

`xd fz` es el comando más interactivo y eficiente del conjunto de herramientas de `x docker`. Basado en una interfaz TUI implementada con `fzf`, integra las funciones de gestión de imágenes y contenedores y ofrece navegación, búsqueda difusa, vista previa y operaciones unificadas. Es la herramienta principal para el uso diario y frecuente.

### Resumen de funciones

* 📦 Cambio entre la vista de imágenes y la de contenedores (atajos: `tab` o `ctrl-s`);
* 🔍 Vista previa en tiempo real de la salida de `docker inspect` del elemento seleccionado (admite ajuste de línea, zoom y ocultar);
* ⌨️ Abundantes atajos para búsqueda difusa y operaciones rápidas;
* 📜 El menú de operaciones incluye: entrar en un contenedor, ver logs, eliminar una imagen, ejecutar un contenedor, etc.

### Referencia de atajos

| Atajo | Descripción de la función |
|----------|---------------------|
| `tab`/`ctrl-s` | Cambiar entre la vista de contenedores y la de imágenes |
| `enter` | Abrir el menú de operaciones |
| `ctrl-w` | Alternar el ajuste de línea de la ventana de vista previa |
| `ctrl-r` | Alternar el tamaño de la ventana de vista previa / ocultarla |
| `↑ / ↓` | Selección arriba / abajo |

### Uso

```bash
x docker fz
```

![3](/es/image/mod/docker.1_3.webp)

Por defecto entra en la vista de contenedores y puedes cambiar a la vista de imágenes con el atajo `ctrl-s`.

![4](/es/image/mod/docker.1_4.webp)

### Escenarios de uso recomendados

* Cuando gestionas muchos contenedores e imágenes y necesitas localizar rápido un recurso concreto;
* Cuando no recuerdas el ID del contenedor pero sí el nombre o el puerto;
* Cuando quieras completar operaciones de start, stop y delete directamente en la línea de comandos sin salir de la interfaz;
* Cuando necesites ver los detalles del contenedor o los metadatos de la imagen para decidir sobre una actualización.

### ¿Por qué elegirlo?

Frente a `xd ps` o `xd images`, `fz` ofrece una experiencia interactiva más completa y permite resolver más operaciones del día a día sin necesidad de una GUI: encaja con usuarios de nivel intermedio a avanzado.


## 3. GUI de terminal: `xd lz`

`xd lz` invoca el comando [lazydocker](https://github.com/jesseduffield/lazydocker). lazydocker es una herramienta gráfica de terminal completa para gestionar recursos de Docker como contenedores, imágenes, redes y volúmenes.

Forma de ejecutarlo:

```bash
xd lz
```

Equivale a ejecutar directamente:

```bash
lazydocker
```

![5](/es/image/mod/docker.1_5.webp)

### Características

* Vista dividida en contenedores, imágenes, redes, logs y otros módulos;
* Admite la consulta de logs, la supervisión del estado y el análisis de recursos;
* Operaciones intuitivas, adecuadas para principiantes y para quien está acostumbrado a las interfaces gráficas.

### Escenarios aplicables

* Observar los logs en tiempo de ejecución o el uso de recursos de los contenedores;
* Depurar problemas de red de los contenedores;
* Supervisar de forma integral los recursos de varios módulos a la vez.

La diferencia con `xd fz` es que `lz` hace más énfasis en la "observación continua" y en la "perspectiva de pila completa": es adecuado para quien necesita una visión del estado más completa.


## 4. Resumen: ¿cómo coordinar el uso de cada comando?

`x docker` cubre todas las capacidades, desde la línea de comandos hasta la interfaz interactiva y la interfaz gráfica. Elige con flexibilidad según tus necesidades y el entorno del terminal:

| Comando | Propósito principal | Escenario recomendado |
|---------|-------------|---------------------|
| `x docker ps` | Ver el estado de los contenedores | Obtener rápido los contenedores en ejecución, usar en scripts |
| `x docker images` | Ver las imágenes locales | Limpieza de imágenes, comparación de versiones, filtrado por texto |
| `x docker fz` | Gestión interactiva eficiente de recursos | Herramienta principal del día a día, para quien trabaja con muchos contenedores |
| `x docker lz` | Visualización y gestión mediante GUI | Observar logs, diagnosticar el estado, organizar visualmente los recursos |

Recomendaciones prácticas de flujo de trabajo:

* Operaciones interactivas diarias: usa la interfaz interactiva que ofrece `x docker fz` para explorar y gestionar recursos de contenedor rápidamente.
* Consultas por lotes y tareas de limpieza en scripts: usa `x docker ps/images` para el procesamiento automatizado.
* Supervisión del estado y análisis de logs: usa `x docker lz` para ver rápido el estado en ejecución y los logs de los contenedores, mejorando el diagnóstico.


Con el conjunto de herramientas de `x docker` no solo mejoras la eficiencia en la gestión de recursos de contenedor, sino que además unificas los puntos de entrada de las operaciones y mejoras la experiencia de interacción en la terminal. Ese es también el objetivo central de `x-cmd`: **hacer más con menos comandos; mantener una experiencia de operación coherente en más entornos.**
