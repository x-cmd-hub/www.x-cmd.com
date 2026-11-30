---
url: /es/mod/notify/cookbook-1.md
---

# No son solo notificaciones — deja que los agentes de IA te avisen de forma proactiva

Tu build lleva horas en marcha, cambiaste a otra ventana y olvidaste volver a mirarlo. Un agente de IA lleva minutos trabajando en segundo plano y no tienes ni idea de si ha terminado: un solo comando `x notify` resuelve todo eso.

`x notify` es una herramienta de notificaciones de escritorio multiplataforma que funciona en macOS, Linux y Windows / WSL. Detecta tu sistema automáticamente y llama al backend de notificaciones nativo correspondiente (osascript / notify-send / PowerShell), de modo que aparece un aviso del sistema en cualquier escenario.

Pero su verdadero valor va más allá: **permitir que los agentes de IA te avisen de forma proactiva cuando las tareas terminan**. Eso es lo que `x notify` viene a hacer.

## Inicio rápido

### Enviar una notificación básica

Solo pasa el contenido de la notificación. El título por defecto es `X-CMD Notify`:

```bash
x notify "compilación terminada"
```

### Personalizar el título de la notificación

Usa `--title` (o `-t`) para poner un título que te permita reconocer la notificación al instante:

```bash
x notify --title "Build" "compilación terminada"
```

### Usar un icono personalizado

En Linux y Windows puedes indicar la ruta de un icono con `--icon` (o `-i`):

```bash
x notify --icon /usr/share/icons/Adwaita/symbolic/status/dialog-warning.svg "tarea completada"
```

## Deja que los agentes de IA envíen notificaciones

Cuando un agente de IA ejecuta una tarea larga, no puedes quedarte mirando la terminal todo el tiempo. El agente termina en silencio, sin bucle de retroalimentación, salvo que le preguntes tú. `x notify` cubre esa carencia: deja que el agente muestre una notificación del sistema al terminar, visible estés en la ventana que estés.

Cualquier agente de IA con capacidad de ejecutar comandos de shell (OpenClaw, Claude Code, Cursor, Windsurf, etc.) puede llamar a `x notify` directamente, sin configuración adicional.

### OpenClaw

Añade una llamada a la notificación al final de la definición de una skill de OpenClaw para recibir avisos automáticos cuando terminen las tareas:

```text
Tras completar todos los pasos, ejecuta el siguiente comando para enviar una notificación:
x notify --title "OpenClaw" "Tarea {task_name} completada"
```

### Claude Code

Claude Code tiene acceso a las herramientas de shell: basta con decírselo en la conversación:

```text
Genera el informe del proyecto de esta semana y avísame con x notify cuando esté listo
```

Claude Code ejecutará automáticamente `x notify --title "X-CMD Notify" "Informe semanal generado"` al final de la tarea.

Para automatizar más, puedes escribir reglas de hook en `CLAUDE.md` para que Claude Code envíe notificaciones por defecto después de cada tarea larga. También puedes incrustar la lógica de notificación directamente en las definiciones de `/skill`.

## FAQ

### Q: ¿Por qué no funciona `--icon` en macOS?

El comando `osascript display notification` de macOS no admite parámetros de icono personalizado. `--icon` se ignora en silencio en macOS. Esta opción solo surte efecto en Linux (notify-send) y Windows (PowerShell).

### Q: ¿`notify-send` no aparece en Linux?

`notify-send` forma parte del paquete `libnotify`. Instálalo según tu distribución:

- Ubuntu/Debian: `sudo apt install libnotify-bin`
- Fedora: `sudo dnf install libnotify`
- Arch: `sudo pacman -S libnotify`

### Q: ¿Cómo hago que los agentes de IA (OpenClaw / Claude Code) envíen notificaciones?

Escribe los comandos `x notify` directamente en el prompt o en la definición de la skill del agente. Cuando el agente tiene acceso a las herramientas de shell, la notificación se invoca automáticamente. Uso típico:

```bash
# Encadenando comandos
x claude -p "tarea larga" && x notify --title "Agent" "hecho"

# Escribirlo directamente (en el prompt)
Tras completar la tarea, ejecuta x notify --title "Tarea del agente" "Tarea completada"
```

### Q: ¿Qué pasa con los caracteres especiales en los mensajes (comillas, barras invertidas)?

No te preocupes. `x notify` escapa automáticamente las comillas y las barras invertidas de `msg` y `title` para adaptarse a la interfaz de notificaciones de cada plataforma. Solo pasa el contenido tal cual: no hace falta ningún tratamiento manual.

### Q: ¿Funciona bajo Windows WSL?

Sí. Bajo WSL, `x notify` envía notificaciones nativas de Windows a través de PowerShell: funciona tal cual, sin configuración adicional.
