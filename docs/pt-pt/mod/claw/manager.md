---
url: /pt-pt/mod/claw/manager.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> manager

Subcomando predefinido do x claw. Conversa com o administrador principal para gerir plataformas IM, histórico de conversas e tarefas agendadas.


::: tip Escreve x claw para entrares neste modo.
No modo interativo, descreve diretamente as necessidades complexas, por ex. “acompanha as issues do GitHub do x-cmd e avisa-me sobre novidades”.

O modo de mensagem única resolve tudo numa frase, por ex. x claw 'que mensagens importantes há hoje no grupo do Feishu'.
:::


## Exemplos

Configuração inicial — uma frase e a IA liga as tuas plataformas de IM

```sh
x claw
> "我刚装好，帮我连上微信和飞书群"

```

Deixa a IA acompanhar diariamente as notícias e enviar-te conteúdo relevante

```sh
x claw
> "每天早上 8 点帮我扫一遍 Hacker News 和 GitHub Trending，有 AI 相关的推给我"

```

Vibe coding: entrega tarefas de desenvolvimento à IA e sê notificado quando terminarem

```sh
x claw
> "帮我重构这个模块，不用等我，搞完通知我"
> "issue #123 那个功能，帮我实现一下，后台跑，搞完通知我"

```

Multiplataforma: resume a partir de um grupo e envia para outros

```sh
x claw
> "把飞书群今天的重要讨论整理成公告，发到企业微信和 Telegram"

```

Tarefa rápida: resume as discussões e extrai as ações numa frase

```sh
x claw '总结一下飞书群今天的讨论，把待办事项列出来'
```

## Utilização

```sh
x claw manager
```