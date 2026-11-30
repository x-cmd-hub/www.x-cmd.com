---
url: /es/mod/codex/cookbook-4.md
---

# `x codex skill` - Agrega la sabiduría de la comunidad para que tu asistente de IA domine al instante el análisis y la automatización.

**Skill** es una extensión de las capacidades de un asistente de IA. Si consideramos el modelo grande como el "cerebro", la Skill es su "caja de herramientas". Con el comando `x codex skill` puedes obtener rápidamente skills listas para usar (análisis de documentos, análisis de código, llamadas a la API, etc.) de la comunidad de x-cmd e integrarlas sin problemas en tu flujo de trabajo.

## Descubre skills: explora la sabiduría de la comunidad

Antes de empezar, puedes recorrer la biblioteca de skills preparada de la comunidad de x-cmd. Estas skills se han optimizado a fondo para distintos escenarios de productividad.

```bash
# Consultar la lista de Agent Skills compartidas por la comunidad
x codex skill ll
```

![1](/es/image/mod/codex.4_1.webp)

- Identificar identificadores: la lista muestra identificadores como anthropics/docx (análisis de Word) o anthropics/frontend-design (diseño frontend), etc.

- Ver detalles: con este comando localizas rápido la skill adecuada para tu tarea actual.

## Instala skills: plug and play

Cuando encuentres una skill que encaje con las necesidades de tu proyecto, usa el comando add para lograr una "mejora en un clic".

```bash
# Añadir la skill de análisis profundo de docx al proyecto actual
x codex skill add anthropics/docx
```

- Operación automática: este comando crea automáticamente un directorio `.codex/skills` y descarga en él los archivos relacionados con la skill anthropics/docx.
- Carga sin configuración: no hace falta modificar ninguna configuración global. Cuando ejecutas x codex, la IA recorre automáticamente ese directorio y "despierta" las capacidades pertinentes.

## Gestiona las skills: mantén tu proyecto ligero

A medida que tu proyecto evoluciona, puede que necesites ordenar o actualizar tu caja de herramientas.

### Ver las skills instaladas

Comprueba qué "superpoderes" tiene la IA en el entorno de proyecto actual:

```bash
x codex skill ls
```

### Eliminar skills innecesarias

Mantén tu proyecto ordenado y evita interferencias por tener demasiadas skills cuando la IA procesa tareas sencillas:

```bash
x codex skill rm anthropics/docx
```

## Preguntas frecuentes (FAQ)

### P1: ¿Puedo personalizar las skills?

¡Claro! Solo tienes que crear una carpeta dentro de `.codex/skills` y escribir un script de ejecución y un SKILL.md.

### P2: ¿Puedo añadir skills directamente desde una URL de GitHub?

El comando `x codex skill add` evoluciona constantemente y en el futuro permitirá añadir skills directamente mediante una URL de GitHub o la dirección de un repositorio Git privado.
