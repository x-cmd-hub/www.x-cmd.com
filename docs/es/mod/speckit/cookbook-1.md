---
url: /es/mod/speckit/cookbook-1.md
---

# x speckit: Deja que las especificaciones impulsen la IA y construye software de calidad de forma eficiente

Spec kit es un kit de herramientas de código abierto pensado para ayudar a los desarrolladores a construir software de calidad más rápido con la metodología "Spec-Driven Development" (SDD). En los modelos de desarrollo tradicionales, el código es el núcleo y las especificaciones suelen quedar apartadas en un cajón cuando ya ha empezado la programación. Spec kit cambia esa situación elevando las "especificaciones" a artefactos núcleo ejecutables, a partir de los cuales se puede generar directamente una implementación que funciona. Así, los desarrolladores pueden fijarse más en los escenarios de producto y en resultados predecibles que en escribir cada línea de código desde cero.

x speckit es una capa de mejora inteligente para Spec kit. Detecta automáticamente si tienes Spec kit instalado y, si no lo tienes, lo descarga e instala según tu entorno de sistema.

## Inicializar el proyecto

Para crear un proyecto nuevo, ejecuta el comando `init`:

```bash
x speckit init <project_name>
```

Sustituye `<project_name>` por el nombre de tu proyecto y Spec kit te guiará para elegir los AI Agents. También puedes omitir el nombre del proyecto e inicializarlo directamente en el directorio actual:

```bash
x speckit init
```

Tras la inicialización se generan directorios como `.specify/`, `templates/`, `specs/`, `scripts/` y las plantillas relacionadas. Estas plantillas inyectan automáticamente toda una serie de comandos de barra `/speckit.*` para que los usen las herramientas de IA.

## Interactuar con el AI Agent

Una vez iniciado el AI Agent en el directorio del proyecto, puedes guiar a las herramientas de IA en el desarrollo basado en especificaciones mediante los comandos `/speckit.*`.

### Definir las reglas del proyecto

Este es el punto de partida de todo el proceso: aquí se establecen los principios y las restricciones globales e innegociables del proyecto.

- **Comando**: `/speckit.constitution`
- **Propósito**: Define las "leyes" dentro del alcance del proyecto: principios innegociables que el LLM debe seguir bajo cualquier circunstancia. Por ejemplo, las limitaciones del stack tecnológico, la gestión de dependencias, los formatos de archivo, etc.
- **Prompt de ejemplo**:

    ```bash
    /speckit.constitution Este es un sitio web de blog personal que debe mantenerse ligero y rápido.
    Todo el contenido de los artículos debe escribirse en formato Markdown.
    La configuración o los metadatos del sitio (como etiquetas o categorías) deben guardarse en formato JSON.
    No deben introducirse frameworks de front-end pesados (como React o Vue); prioriza HTML, CSS y JavaScript nativos.
    ```

- **Salida**: Genera un archivo `constitution.md` en el directorio `.specify/memory/` con el conjunto de principios núcleo.

### Plantear los requisitos del proyecto

Partiendo de la constitución, empezamos a describir en detalle los requisitos funcionales del proyecto.

- **Comando**: `/speckit.specify`
- **Propósito**: A partir de la descripción en lenguaje natural que proporciona el usuario, genera un documento de especificaciones estructurado con historias de usuario, requisitos funcionales, criterios de éxito, etc. Este documento se centra por completo en la funcionalidad, sin entrar en la implementación técnica.
- **Prompt de ejemplo**:

    ```bash
    /speckit.specify Quiero crear un sitio web de blog personal.
    La página de inicio debe mostrar los 10 artículos más recientes en forma de lista, con título, resumen y fecha de publicación en cada artículo.
    Los artículos deben admitir etiquetas para facilitar la categorización y el filtrado.
    El estilo de diseño debe ser limpio y moderno, con un tema claro y dando prioridad a la experiencia de lectura.
    Al hacer clic en los títulos de los artículos se debe ir a la página de texto completo, con recomendaciones de artículos relacionados con las mismas etiquetas al final de la página.
    ```

- **Salida**: Genera el archivo `spec.md` como base de todos los pasos posteriores y también crea el archivo `checklists/requirements.md`.

### Definir los detalles técnicos

Cuando los requisitos funcionales están claros, se puede planificar la implementación técnica.

- **Comando**: `/speckit.plan`
- **Propósito**: A partir de `spec.md` y de la dirección técnica indicada por el usuario, genera un plan técnico detallado. Incluye la elección de tecnología, la estructura de archivos, los modelos de datos, los contratos de API, etc.
- **Prompt de ejemplo**:

    ```bash
    /speckit.plan Usaremos un script sencillo de Node.js para construir este sitio web estático.
    Los artículos se guardarán como archivos Markdown en el directorio `content/posts/`.
    Escribe diez artículos en torno al análisis del código fuente del proyecto yazi para hacer pruebas.
    El script de build debe poder leer archivos Markdown y convertirlos en HTML.
    Los archivos estáticos generados (HTML, CSS, JS) se publicarán en el directorio `dist/` para desplegarlos directamente.
    ```

- **Salida**: Genera `plan.md`, `research.md`, `data-model.md` y `contracts/README.md`, desarrollando en detalle el plan de implementación técnica.

### Generar las tareas

Divide el gran plan en tareas concretas que el LLM pueda ejecutar paso a paso.

- **Comando**: `/speckit.tasks`
- **Propósito**: Sintetiza toda la información de `constitution`, `spec.md` y `plan.md` para generar una lista de tareas ordenada y ejecutable. Es el conjunto de instrucciones directo para que el LLM implemente el proyecto.
- **Salida**: Genera el archivo `tasks.md`, donde las tareas se agrupan y se ordenan por historia de usuario para asegurar una implementación lógica.

### Implementación

Todos los preparativos están listos; ahora empieza la implementación final del código.

- **Comando**: `/speckit.implement`
- **Propósito**: Indica al LLM que siga estrictamente la lista de tareas de `tasks.md`, generando y modificando el código paso a paso hasta completar el proyecto entero.
- **Salida**: Los archivos de código fuente del proyecto.
