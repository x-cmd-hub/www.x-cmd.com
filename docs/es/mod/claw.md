---
url: /es/mod/claw.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span>

Conecta tu IA (Claude, Kimi, Codex, etc.) a WeChat, Qywx, Feishu y Telegram.

Menciona al bot en un chat de grupo y la IA buscará, programará y procesará datos de forma autónoma, enviando los resultados de vuelta.

Simply escribe x claw para hablar con el administrador de IA: gestiona plataformas, explora el historial de chat y configura tareas programadas.


::: tip Escribe x claw para hablar con el administrador de IA: gestiona plataformas IM, explora el historial de chat y configura tareas programadas.
x claw start inicia el servicio en segundo plano; luego usa x claw connect &lt;im&gt; para conectar una plataforma.

x claw 'msg' para consultas rápidas o tareas puntuales sin entrar en el modo interactivo.
:::


## Ejemplos

Ejemplo: Hablar con el administrador de IA

```sh
x claw
```

Ejemplo: Iniciar el servicio en segundo plano de claw

```sh
x claw start
```

Ejemplo: Conectar WeChat después de iniciar el servicio

```sh
x claw connect weixin
```

Ejemplo: Consulta rápida del historial de chat para obtener un resumen

```sh
x claw '今天飞书群有什么重要消息'
```

Ejemplo: Resumir una discusión y extraer las tareas pendientes en una frase

```sh
x claw '总结一下飞书群今天的讨论，把待办事项列出来'
```

Ejemplo: Iniciar el servicio y conectar todos los grupos de Feishu

```sh
x claw start && x claw connect feishu:groups
```

Ejemplo: Consultar el estado del servicio, las conexiones IM y las tareas programadas

```sh
x claw status
```

Ejemplo: Ver los registros del servicio claw

```sh
x claw log
```

## Subcomandos

| Nombre | Descripción |
| ------- | ------- |
| [x claw start](/es/mod/claw/start.md) | Iniciar el servicio en segundo plano de x claw |
| [x claw stop](/es/mod/claw/stop.md) | Detener el servicio en segundo plano de x claw; el bot deja de recibir y responder |
| [x claw restart](/es/mod/claw/restart.md) | Reiniciar el servicio en segundo plano de x claw y reconectar las plataformas IM |
| [x claw service](/es/mod/claw/service.md) | Gestionar el servicio en segundo plano de x claw |
| [x claw status](/es/mod/claw/status.md) | Mostrar el estado del servicio de puerta de enlace |
| [x claw log](/es/mod/claw/log.md) | Mostrar el registro del servicio de puerta de enlace (ordenado por cronología) |
| [x claw connect](/es/mod/claw/connect.md) | Conectar a una o más plataformas IM y activar el canal de escucha de mensajes. Admite varias plataformas a la vez. |
| [x claw disconnect](/es/mod/claw/disconnect.md) | Desconectar una o más plataformas IM y detener la escucha de mensajes. Admite varias plataformas a la vez. |
| [x claw agentrequest](/es/mod/claw/agentrequest.md) | Enviar una solicitud de mensaje al agente de IA para que ejecute una tarea y responda en la sesión de IM indicada. |
| [x claw weixin](/es/mod/claw/weixin.md) | Herramientas de consulta de mensajes de WeChat |
| [x claw telegram](/es/mod/claw/telegram.md) | Herramientas de consulta de mensajes de Telegram |
| [x claw feishu](/es/mod/claw/feishu.md) | Herramientas de consulta de mensajes de Feishu |
| [x claw cron](/es/mod/claw/cron.md) | Gestión de tareas programadas (envuelve x cron) |
| [x claw harness](/es/mod/claw/harness.md) | Mostrar o cambiar el agente de ejecución predeterminado que usa claw (p. ej., claude, codex, kimi-cli). |
| [x claw manager](/es/mod/claw/manager.md) | Subcomando predeterminado de x claw. Habla con el administrador principal para gestionar plataformas IM, historial de chat y tareas programadas. |
| [x claw workspace](/es/mod/claw/workspace.md) | Comprobar y actualizar manualmente las plantillas del espacio de trabajo |
| [x claw init](/es/mod/claw/init.md) | Inicializa la configuración del agente de IA requerida por claw (ejecuta x agent init internamente) |
| [x claw qywx](/es/mod/claw/qywx.md) | Herramientas de consulta de mensajes de Qywx |
