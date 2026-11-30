---
url: /es/mod/get-started.md
---

# Qué es un mod (módulo) en x-cmd

En **X-CMD** la funcionalidad se organiza en **módulos (mod)**. Cada módulo representa una unidad funcional independiente con entradas y salidas relativamente claras. No necesitas guiarte por la lógica interna de implementación; basta con usar una forma de invocación sencilla e intuitiva. Por ejemplo:

```bash
x path   # Abre la herramienta TUI de gestión de PATH que ofrece X-CMD
x ip     # Obtiene las direcciones IP local y pública
x ascii  # Muestra la tabla de codificación ASCII
```

Este diseño te deja combinar los módulos como si fueran "piezas de construcción" para montar rápido los flujos de trabajo que necesitas.

---

**Tanto las personas como los agentes de IA pueden invocar estos módulos con una única interfaz `x <mod>`. Este diseño es especialmente importante en la era de la IA:**

::::ul
:::li Un lenguaje común para personas e IA
Las herramientas CLI tradicionales tienen sintaxis y convenciones de argumentos muy distintas — son difíciles de memorizar para una persona y fáciles de equivocar para la IA.<br>
`x <mod>` ofrece una gramática unificada que tanto personas como agentes de IA pueden entender y usar — el mismo comando se puede teclear a mano o generar y ejecutar con IA, sin traducción de por medio.
:::

:::li Instalación automática bajo demanda, sin configuración manual
A los agentes de IA les hacen falta a menudo herramientas como jq, python o ffmpeg para completar una tarea. Si no están instaladas, la tarea se atasca.<br>
Los módulos de X-CMD descargan automáticamente las herramientas necesarias en la primera invocación — sin necesidad de permisos de root. La IA no tiene que averiguar "cómo se instala"; simplemente funciona.
:::

:::li Consistencia entre plataformas
El mismo comando `x <mod>` se comporta igual en macOS, en Linux y dentro de contenedores.<br>
Para la IA esto significa generar un comando una vez y ejecutarlo en cualquier sitio — sin lógica específica de plataforma.
:::

:::li Todo incluido
Un único script de instalación desbloquea más de 100 módulos: llamadas a APIs en la nube, gestión de paquetes, operaciones con Git, procesamiento de datos y mucho más.<br>
Dale a un agente de IA una máquina limpia, instala X-CMD y tiene una cadena de herramientas completa — sin instalar y configurar herramienta por herramienta.
:::
::::

## Clasificación de los módulos y sus funciones

Los módulos que ofrece X-CMD se pueden dividir, a grandes rasgos, en estas categorías:

::::ul
:::li Agentes de IA y grandes modelos
Invoca grandes modelos de referencia, motores de inferencia locales o agentes de IA para tareas de código directamente desde la línea de comandos.

- **Agentes de IA**: [openclaw](/es/mod/openclaw), [claude](/es/mod/claude), [codex](/es/mod/codex)
- **Grandes modelos en la nube**: [openai](/es/mod/openai), [gemini](/es/mod/gemini), [moonshot](/es/mod/moonshot)
- **Grandes modelos locales**: [llmf](/es/mod/llmf), [ollama](/es/mod/ollama), [whisper](/es/mod/whisper)
:::

:::li Funciones básicas y envoltorios
Estos módulos aportan **funciones básicas de shell/awk** que facilitan la escritura de scripts y el desarrollo diario.

- **Procesamiento de cadenas**: módulo [str](/es/mod/str)
- **Aserciones de prueba**: módulo [assert](/es/mod/assert)
:::

:::li Mejoras de los comandos del sistema
Amplían y modifican las herramientas del sistema ya existentes para que resulten más intuitivas y fáciles de usar.

- **Mejoras en la gestión de paquetes**: [apt](/es/mod/apt), [apk](/es/mod/apk), [dnf](/es/mod/dnf), [pacman](/es/mod/pacman), [brew](/es/mod/brew)
- **Mejoras en las herramientas del sistema**: como [ps](/es/mod/ps), [id](/es/mod/id)
- **Compresión y descompresión**: [z/uz](/es/mod/zuz)
:::

:::li Descarga y ampliación de herramientas de línea de comandos
X-CMD ofrece un mecanismo unificado para obtener y extender herramientas existentes:

- **Ampliaciones basadas en pkg**: como [jq](/es/mod/jq), [python](/es/mod/python), [ffmpeg](/es/mod/ffmpeg)
- **Ampliaciones basadas en scripts oficiales**: como [asdf](/es/mod/asdf), [brew](/es/mod/brew)
:::

:::li Cliente ligero de servicios en la nube
Clientes ligeros implementados con shell/awk/curl para invocar rápidamente servicios en la nube o APIs.

- **Alojamiento de código**: [GitHub](/es/mod/gh), [Gitee](/es/mod/gt), [GitLab](/es/mod/gl)
- **Servicios en la nube**: [gddy](/es/mod/gddy) para GoDaddy, [bwh](/es/mod/bwh) para Bandwagon
- **SaaS/servicios de datos**: [shodan](/es/mod/shodan), [hn](/es/mod/hn), [cht](/es/mod/cht), [tldr](/es/mod/tldr)
:::

:::li Módulos para desarrollo, pruebas y operación
Estos módulos van dirigidos a usuarios profesionales y cubren desde la gestión del entorno hasta el embellecimiento del terminal:

- **Herramientas de desarrollo**: [git](/es/mod/git), [gitconfig](/es/mod/gitconfig), [githook](/es/mod/githook)
- **Gestión del entorno**: herramientas de gestión de paquetes que se instalan sin privilegios: [pkg](/es/pkg/), [env](/es/mod/env)
- **Operación y embellecimiento**: módulos de temas de terminal para entornos con varios servidores: [theme](/es/mod/theme)
- **Herramientas auxiliares**: [ascii](/es/mod/ascii)
:::
::::
