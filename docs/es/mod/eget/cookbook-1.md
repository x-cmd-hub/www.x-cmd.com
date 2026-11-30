---
url: /es/mod/eget/cookbook-1.md
---
# Las herramientas de IA de código abierto imprescindibles de 2026 — todas instaladas con x eget

Es 2026 y las herramientas de programación con IA están por todas partes. Claude Code, Codex CLI, OpenCode: se han convertido en el día a día de muchos desarrolladores. Las herramientas en sí son geniales, pero después de usarlas un tiempo empiezan a aflorar algunos puntos dolorosos: los tokens se consumen demasiado rápido, hay que estar manejando varios agentes a la vez y nunca acabas sabiendo del todo qué está haciendo cada agente. Veamos las herramientas que atacan esos puntos dolorosos concretos:

```bash
eval "$(curl https://get.x-cmd.com)"
x eget use rtk
x eget use abtop
x eget use ogulcancelik/herdr
```

## rtk: Todo desarrollador que trabaje con IA debería instalarlo

[rtk-ai/rtk](https://github.com/rtk-ai/rtk), 68k estrellas.

```bash
x eget use rtk
```

Resumiendo: es un proxy de CLI. Se coloca entre tu agente de IA y el shell, comprimiendo la salida de los comandos antes de pasársela al modelo.

Imagina esto: le pides a Claude Code que te ayude a depurar algo. Ejecuta `ls`, `cat`, `grep`, `git diff`, `cargo test`, uno tras otro. La salida de cada comando se amontona en la ventana de contexto y la mayor parte es ruido que el modelo no necesita. rtk filtra y comprime esas salidas de forma inteligente. La cifra oficial es un ahorro del 60–90 % de tokens.

Por mi propia experiencia, **el ahorro de tokens está bien, pero la verdadera victoria son las respuestas más rápidas**. Cuando la ventana de contexto no está hasta el borde, el agente responde notablemente más rápido y es menos probable que "olvide" el contexto anterior a mitad de conversación. Esto se nota especialmente en proyectos de Rust: los registros de error de `cargo test` pueden ocupar cientos de líneas y rtk los reduce a lo que de verdad importa.

Es un único binario de Rust con una sobrecarga por debajo de 10 ms y reglas de filtrado para más de 100 comandos. Eso cubre prácticamente cualquier herramienta de CLI a la que recurras en el desarrollo diario.

## abtop: Mira de un vistazo qué hacen tus agentes

[graykode/abtop](https://github.com/graykode/abtop), más de 3.200 estrellas.

```bash
x eget use abtop
```

Si has usado btop o htop, la interfaz de abtop te resultará familiar de inmediato: mismo estilo de TUI, salvo que en lugar de procesos del sistema vigila tus sesiones de agentes de IA.

Descubre automáticamente las sesiones de Claude Code, Codex CLI y OpenCode que están ejecutándose en tu máquina y muestra, para cada agente, el consumo de tokens, el porcentaje de ventana de contexto restante, el estado del límite de peticiones, los procesos hijos y los puertos ocupados, todo en tiempo real.

Lo instalé la primera vez porque tenía tres ventanas de Claude Code funcionando a la vez: una refactorizando el backend, otra construyendo el frontend y otra arreglando la configuración de CI. Al saltar entre ellas perdía rápidamente el hilo de cuál estaba esperando una entrada, cuál había alcanzado el límite de peticiones y cuál había terminado ya. abtop concentra todo eso en una sola pantalla. El estado de cada agente queda claro de inmediato: trabajando, esperando una entrada, limitado por peticiones, terminado.

## herdr: tmux para agentes de IA

[ogulcancelik/herdr](https://github.com/ogulcancelik/herdr), más de 10k estrellas.

```bash
x eget use ogulcancelik/herdr
```

Si abtop te ayuda a _ver_ a todos tus agentes, herdr te ayuda a _gestionarlos_. Es un multiplexor de agentes para el terminal: piénsalo como tmux, pero para agentes.

Cada agente se ejecuta en su propio panel de terminal real (no un seudoterminal emulado, así que incluso las TUI a pantalla completa se renderizan bien), con una barra lateral que marca el estado de cada agente: 🔴 blocked / 🟡 working / 🔵 complete / 🟢 idle. Puedes dividir paneles, usar pestañas y espacios de trabajo y arrastrar con el ratón, igual que en tmux.

Lo que me convenció de herdr es la **persistencia de sesión**. Cierra tu terminal, apaga el portátil: los agentes no mueren. Un servidor en segundo plano sigue funcionando y puedes reconectarte desde otra terminal (o incluso por SSH desde el móvil) y continuar justo donde lo dejaste, con el estado de todos los agentes intacto. Para tareas largas como refactorizaciones a gran escala, no tienes que vivir con el miedo de que se te caiga la conexión del terminal.

A diferencia de muchas herramientas de gestión de agentes, herdr no es una aplicación de GUI. Es un único binario de Rust (unos 10MB), sin shell de Electron, sin restricciones del sistema operativo, sin registro de cuenta y sin telemetría. Se ejecuta en tu terminal y se siente tan natural como usar tmux.

## x eget: Instalar herramientas de IA de código abierto

Probablemente has notado algo: las tres herramientas comparten exactamente el mismo patrón de comando de instalación, `x eget use` seguido de un nombre de repositorio.

[x eget](https://x-cmd.com) hace algo sencillo: descarga el binario ya compilado por el autor desde la página oficial de Release de GitHub / GitLab / Codeberg, lo extrae y lo deja en `~/.local/bin`. Resuelve un problema real: **muchas herramientas nuevas que crecen rápido aún no han llegado a Homebrew ni a apt, y esperar a que las recoja un gestor de paquetes puede llevar semanas o incluso meses**. x eget tira directamente del release oficial, así que estás ejecutando la última versión el mismo día que se publica una herramienta de IA.

Otra cosa que valoro: las descargas de GitHub suelen ser lentísimas desde ciertas redes. Cuando una descarga se queda atascada, `x eget` recurre automáticamente al alojamiento acelerado de x-cmd: no hace falta que configures proxies o espejos por tu cuenta.

El uso diario se reduce a dos comandos:

- `x eget use <repo>` — instala en `~/.local/bin`
- `x eget upgrade --all` — actualiza a la última versión, con un solo comando, todas las herramientas instaladas mediante x eget

Y lo mejor de todo: x eget es un submódulo del conjunto de herramientas de x-cmd, implementado en shell puro: sin sudo y sin dependencias. Funciona tanto si estás en tu máquina local, en un servidor, en un contenedor o en una canalización de CI.

## Para cerrar

Estas cuatro herramientas son mi montaje actual: rtk para ahorrar tokens, abtop para monitorizar, herdr para gestionar los agentes y x eget para encargarse de las instalaciones. Si todavía no las has probado, dales una vuelta.

```bash
eval "$(curl https://get.x-cmd.com)"
x eget use rtk
x eget use abtop
x eget use ogulcancelik/herdr
```
