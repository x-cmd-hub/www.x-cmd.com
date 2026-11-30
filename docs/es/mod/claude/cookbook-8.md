---
url: /es/mod/claude/cookbook-8.md
---

# Herramienta de gestión de sesiones de Claude Code - x claude session para revisar el historial de forma interactiva

Cuanto más usas Claude Code, más archivos de historial de sesión se acumulan en tu disco. Estos registros suelen estar llenos de datos sin valor: sesiones vacías, sesiones temporales con una única frase de prueba y, a veces, información sensible del proyecto que no debería conservarse. Además, esos datos redundantes no solo ocupan espacio, también hacen que recuperar la última tarea con el comando `resume` sea una pesadilla, y revisar y borrar cada archivo a mano resulta demasiado tedioso.

Para resolverlo, `x claude sess` ofrece un conjunto completo de herramientas que te permite recorrer el historial rápidamente desde una **interfaz interactiva de FZF** e incluye mecanismos cómodos de limpieza para mantener tu entorno de desarrollo en orden.

## Lo esencial: vista previa interactiva con FZF

`x claude sess` integra la aplicación de terminal FZF y te deja recorrer las conversaciones desde una interfaz interactiva, viendo de un vistazo cuándo ocurrieron las sesiones, a qué proyectos pertenecen y qué contienen.

**Es la mejor herramienta para responder a la pregunta «¿Qué le pedí a Claude que cambiara la semana pasada?»**

![1](/es/image/mod/claude.6_1.webp)

Ejecuta el siguiente comando para arrancarla:

```bash
x claude sess
```

Además, cuando encuentres la sesión que te interesa, basta con seleccionarla y pulsar Enter para abrir el menú de acciones. Así puedes hacer estas operaciones en un momento, sin memorizar parámetros de comando complejos:

![2](/es/image/mod/claude.6_2.webp)

- Reanudar la conversación: restaura el contexto directamente y retomas las tareas a medias.
- Ver detalles: lee el contenido completo de la sesión en modo pantalla completa.
- Eliminar la sesión: limpia de inmediato esa sesión inútil o incorrecta.

## Mantener el orden: limpieza de sesiones

Cuando demasiadas sesiones antiguas empiezan a reducir la eficiencia de tu trabajo, la limpieza periódica se hace necesaria. `x claude sess rm` ofrece una funcionalidad de borrado segura y flexible.

### 1. Vista previa segura (dry run)

Antes de borrar, conviene ver primero qué se va a eliminar, para no perder registros importantes por accidente:

```bash
# Solo muestra las sesiones que se van a borrar, no ejecuta ninguna operación
x claude sess rm --dry-run <session_id>
```

![3](/es/image/mod/claude.6_3.webp)

### 2. Eliminación por lotes

Admite borrar de una vez varios identificadores de sesión indicados, para despachar rápido las sesiones basura:

```bash
x claude sess rm <session_id_1> <session_id_2> <session_id_3>
```

## Preguntas frecuentes (FAQ)

### P1: ¿Puedo ver todo el historial de Claude Code sin entrar en los directorios de cada proyecto?

Sí. Con `x claude sess ls -a` puedes listar las sesiones históricas de todas las rutas de proyecto de esta máquina. Del mismo modo, en el modo interactivo de FZF se cargan normalmente índices globales (según la configuración concreta), lo que te permite buscar contexto entre proyectos.

### P2: ¿Cómo veo el contenido completo de una sesión antigua sin borrarla?

Si no necesitas búsqueda interactiva y solo quieres imprimir rápido el contenido de una sesión (por ejemplo, para copiarlo a un documento), puedes usar los comandos `cat` o `preview`:

- `x claude sess preview <session_id>`: muestra el hilo de la conversación en un formato conciso y legible (qué preguntó el User, qué respondió el Assistant), ideal para revisarlo de un vistazo.
- `x claude sess cat <session_id>`: vuelca los datos de la conversación en formato TSV/JSON, indicado para procesarlos después (por ejemplo, contar el uso de tokens o analizar patrones de prompts).
