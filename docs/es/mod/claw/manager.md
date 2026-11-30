---
url: /es/mod/claw/manager.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> manager

Subcomando predeterminado de x claw. Habla con el administrador principal para gestionar plataformas IM, historial de chat y tareas programadas.


::: tip Escribe x claw para entrar en este modo.
En el modo interactivo, describe directamente las necesidades complejas, p. ej. "sigue los issues de GitHub de x-cmd y avísame de las novedades".

El modo de un solo mensaje lo resuelve en una frase, p. ej. x claw '¿qué mensajes importantes hay hoy en el grupo de Feishu?'.
:::


## Ejemplos

Configuración inicial: con una frase la IA conecta tus plataformas IM

```sh
x claw
> "我刚装好，帮我连上微信和飞书群"

```

Deja que la IA vigile las noticias a diario y te envíe el contenido relevante

```sh
x claw
> "每天早上 8 点帮我扫一遍 Hacker News 和 GitHub Trending，有 AI 相关的推给我"

```

Vibe coding: delega tareas de desarrollo a la IA y recibe un aviso al terminar

```sh
x claw
> "帮我重构这个模块，不用等我，搞完通知我"
> "issue #123 那个功能，帮我实现一下，后台跑，搞完通知我"

```

Multiplataforma: resume desde un grupo y envía a otros

```sh
x claw
> "把飞书群今天的重要讨论整理成公告，发到企业微信和 Telegram"

```

Tarea rápida: resume las discusiones y extrae las tareas en una frase

```sh
x claw '总结一下飞书群今天的讨论，把待办事项列出来'
```

## Uso

```sh
x claw manager
```