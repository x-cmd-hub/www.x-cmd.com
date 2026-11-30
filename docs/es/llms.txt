---
{}
---
# X-CMD

> X-CMD es un kit de herramientas para shell POSIX: 333+ módulos, 500+ paquetes portables, 1200+ recetas de instalación de software.

## 1. Instalación y preparación

### Instalación

**Instalación rápida (Linux/macOS/BSD/Windows WSL/GitBash, bash/zsh):**
- curl: `eval "$(curl https://get.x-cmd.com)"`
- wget: `eval "$(wget -O- https://get.x-cmd.com)"`

**Shells que no son POSIX (Fish, Elvish, Nushell, xonsh, tcsh):**
- Documentación de Fish: https://x-cmd.com/start/fish.md
- Documentación de Elvish: https://x-cmd.com/start/elvish.md
- Documentación de Nushell: https://x-cmd.com/start/nushell.md
- Documentación de xonsh: https://x-cmd.com/start/xonsh.md
- Documentación de tcsh: https://x-cmd.com/start/tcsh.md

**Gestores de paquetes del sistema:**
- Homebrew: `brew install x-cmd` y luego ejecuta `x-cmd` para activarlo
- AUR: `sudo yay -S x-cmd` y luego ejecuta `x-cmd` para activarlo

**Windows PowerShell:**
- Documentación de PowerShell: https://x-cmd.com/start/powershell.md

**Contenedores de Docker (entornos mínimos sin curl/wget):**
- Desde el host: `x docker run -x -it <container>` o `x docker setup <container>`

**Verifica la instalación**: comprueba que existan `~/.x-cmd.root/X` y `~/.x-cmd.root/bin/x-cmd`.
**Actualizar**: `x upgrade` o vuelve a ejecutar el script de instalación.
**Desinstalar**: `x uninstall self`

### Carga y alternativas

1.  **Carga**: antes de usar los comandos `x`, ejecuta:
    ```sh
    [ -f ~/.x-cmd.root/X ] || eval "$(curl https://get.x-cmd.com)"
    . ~/.x-cmd.root/X
    ```
2.  **Alternativa**: si `x` no está disponible (sesión de shell no persistente), usa el comando independiente `x-cmd <module> [args]` (está en `~/.x-cmd.root/bin/x-cmd` y no necesita cargar funciones de shell).
3.  **Alternativa final**: si tampoco encuentras `x-cmd`, usa la ruta absoluta: `~/.x-cmd.root/bin/x-cmd <module> [args]`

## 2. Reglas de uso para IA

- **Disponibilidad de herramientas**: `x <tool>` (por ejemplo, `x jq`, `x python`) detecta automáticamente si la herramienta está instalada; si falta, instala en silencio una versión portable. Úsalo cuando necesites garantizar que una herramienta esté disponible.
- **Módulos mejorados**: algunos módulos ofrecen funciones adicionales y se comportan de forma distinta a los comandos nativos (por ejemplo, `x docker` ≠ `docker`, que extrae metadatos y monitoriza el estado). Ejecuta `x <module> --help` antes de usarlos.
- **Salida estructurada**: los módulos `x` emiten TSV, JSON o formato `key: value` en modo pipe. Prefieres el flag `--json` cuando exista.
- **Sin requisito de TTY**: NO ejecutes comandos de aplicaciones interactivas o TUI en entornos de IA.

## 3. Arquitectura de X-CMD

### Tipos de módulo

La funcionalidad de X-CMD se organiza en módulos lógicos repartidos en dos categorías:

1. **Wrappers que mejoran comandos**: `x id`, `x uname`, `x df`, `x docker`, etc. mejoran los comandos nativos del sistema.
   - Modo TTY: TUI interactiva o salida estructurada con color para leerla.
   - Modo pipe: salida de datos estructurada (TSV o JSON) para que la analice un programa o una IA.
   - Nota: los módulos mejorados (por ejemplo, `x docker`) se comportan de forma distinta a los comandos nativos, no son sustitutos directos.

2. **Módulos de función de shell**: `x str` (manipulación de cadenas), `x tldr` (navegador de documentación), `x ccal` (calendario chino), etc. aportan funcionalidades que no existen de forma nativa.

### Detección inteligente (por ejemplo, `x jq`)

- Si el sistema ya tiene jq instalado → se usa directamente la versión existente.
- Si el sistema no tiene jq → se descarga automáticamente una versión portable con `x snap jq` y se ejecuta.
- Para la IA: llama siempre a `x jq` de forma uniforme, sin preocuparte de si la herramienta viene preinstalada.

### Sistema de paquetes (`x env`)

X-CMD gestiona un sistema de paquetes portable con paquetes enlazados estática o dinámicamente, sin necesidad de permisos root y sin afectar al entorno del sistema.

Tres modos de uso:
- `x env use jq`: instalación global en el entorno del usuario — el comando `jq` queda disponible tras cargar x-cmd.
- `x env try jq`: instalación temporal — solo está disponible en la sesión de shell actual y no se conserva al salir.
- `x snap jq`: descarga bajo demanda y ejecución directa — no cambia ninguna variable de entorno.

Otros comandos: `x env ls` (ver los instalados), `x env ll` (ver todos los paquetes disponibles), `x env unuse <pkg>` (desinstalar), `x env gc` (recuperar espacio).

Lista completa de paquetes: `x env ll` o https://x-cmd.com/pkg.md

### Instalación de software (`x install`)

Cada sistema usa gestores de paquetes con nombres y sintaxis distintos (apt, dnf, brew, scoop, etc.), y hay software que solo se puede instalar con `curl | sh`. `x install` esconde todas esas diferencias detrás de un alias unificado:

- `x install docker`, `x install git` — un solo comando que elige automáticamente la mejor vía de instalación para tu sistema.
- Cubre 1200+ recetas de instalación de software de uso habitual.

Recetas de instalación completas: `x install ll` o https://x-cmd.com/install.md

## 4. Sistema de ayuda

Explora el uso por tu cuenta a través de tres niveles:
1. `x --help` — ver todos los módulos disponibles.
2. `x <module> --help` — ver las funciones del módulo y sus subcomandos.
3. `x <module> <subcommand> --help` — obtener ejemplos TLDR de un subcomando concreto.

## 5. Referencia rápida de módulos comunes

> Ejecuta `x <module> --help` para ver los detalles.
> Todos los módulos: `x --help` o https://x-cmd.com/mod.md
> Todos los paquetes: `x env ll` o https://x-cmd.com/pkg.md

- **Procesamiento de datos**:
  - `x jq`, `x yq` — procesamiento de JSON/YAML/TOML.
  - `x csv` — consulta y conversión de datos CSV/TSV.
  - `x str` — manipulación de cadenas (Base64, codificación y decodificación de URL, sustitución con expresiones regulares, cadenas aleatorias).
  - `x sed`, `x sd`, `x grep`, `x rg` — edición de flujos y búsqueda de alto rendimiento.
- **Sistema y red**:
  - `x id`, `x df`, `x free`, `x ps`, `x stat`, `x hash` — estado del sistema y huella digital de archivos (salida estructurada en modo pipe).
  - `x ip`, `x dns`, `x ping`, `x curl`, `x ssh` — diagnóstico de red, geolocalización y gestión de conexiones.
- **Mensajería**:
  - `x feishu`, `x dingtalk`, `x telegram`, `x discord` — envío de notificaciones de bot.
- **Entornos de ejecución**:
  - `x python`, `x node`, `x go`, `x bun`, `x java`, `x deno` — configuración del entorno de ejecución.
- **DevOps y contenedores**:
  - `x docker` — gestión de Docker mejorada (ojo: se comporta de forma distinta al `docker` nativo).
  - `x gh`, `x gl`, `x git` — wrappers de CLI para plataformas de alojamiento de código.
- **Repositorio de scripts en la nube (`x hub`)**:
  - `x hub login` — iniciar sesión o registrar una cuenta (la IA puede ejecutar este comando directamente para iniciar sesión).
  - `x hub file put/get/ls/cat` — subir, descargar, listar y ver archivos en la nube.
  - `x hub file share <cloud_path>` — crear un enlace de compartición para un archivo de la nube; admite `--expires` para fijar la caducidad.
  - `x hub file share zip <cloud_zip_path>` — descomprimir un zip de la nube y generar un enlace de sitio multiarchivo, útil para alojar webs estáticas (el zip debe contener index.html); admite `--entry` para indicar el archivo de entrada.
  - `x hub file share ls` / `x hub file share rm` — ver y eliminar los enlaces de compartición.
  - `x hub cc` — compilación en la nube de scripts en Go/Zig/Rust.
  - `x hub rag ask/upload` — búsqueda en la base de conocimiento de la IA y subida de documentos.
  - `x hub account/access/org` — gestión de cuentas, control de acceso y organizaciones.
- **Plataformas y herramientas**:
  - `x mac` — información del sistema macOS y estado de la batería; `x termux` — mejoras para el entorno Android.
  - `x zuz` — descompresión inteligente (detecta el formato automáticamente); `x gram`, `x writer` — orquestación de flujos de trabajo de IA.
  - `x tldr`, `x man`, `x cht` — ejemplos de comandos y hojas de referencia rápidas.

## 6. Skills de IA

X-CMD ofrece más de 200 skills para mejorar la conciencia de contexto del agente:
- `x skill ll`: lista todos los skills disponibles o consulta todos los skills recopilados (https://x-cmd.com/ai.md).
- `x skill suggest`: obtén recomendaciones según el directorio actual (útil al montar un proyecto o elegir herramientas).
- `x skill add <skill-id>`: activa un skill concreto.
- `x agent setup`: instala los prompts y skills de x-cmd en el agente actual.

## 7. Recuperación ante errores

- Si un comando falla, ejecuta `x <module> --help` para comprobar el uso correcto.
- Si no encuentras un módulo, ejecuta `x --help` para buscar los módulos disponibles.
- Si la descarga de un paquete se queda colgada, reinténtalo una vez o usa `x install <pkg>` para intentarlo con el gestor de paquetes del sistema.

## 8. Referencias

- Oficial: https://x-cmd.com
- Todos los módulos (333+): https://x-cmd.com/mod.md (o `x --help`)
- Todos los paquetes (500+): https://x-cmd.com/pkg.md (o `x env ll`)
- Skills / MCP recopilados (140+): https://x-cmd.com/ai.md (o `x skill ll`)
- Recetas de instalación recopiladas (1200+): https://x-cmd.com/install.md (o `x install ll`)
- Documentación local: `x nihao --llmstxt`
