---
url: /pt-br/mod/claw.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span>

Conecte sua IA (Claude, Kimi, Codex, etc.) ao WeChat, Qywx, Feishu e Telegram.

Mencione o bot em um chat de grupo e a IA pesquisará, programará e processará dados de forma autônoma, enviando os resultados de volta.

Basta digitar x claw para falar com o administrador de IA — gerenciar plataformas, navegar pelo histórico de chats e configurar tarefas agendadas.


::: tip Digite x claw para falar com o administrador de IA — gerenciar plataformas IM, navegar pelo histórico de chats e configurar tarefas agendadas.
x claw start inicia o serviço em segundo plano; depois use x claw connect &lt;im&gt; para conectar uma plataforma.

x claw 'msg' para consultas rápidas ou tarefas pontuais sem entrar no modo interativo.
:::


## Exemplo

Exemplo: Falar com o administrador de IA

```sh
x claw
```

Exemplo: Iniciar o serviço em segundo plano do claw

```sh
x claw start
```

Exemplo: Conectar o WeChat depois de iniciar o serviço

```sh
x claw connect weixin
```

Exemplo: Consulta rápida ao histórico de chats para obter um resumo

```sh
x claw '今天飞书群有什么重要消息'
```

Exemplo: Resumir uma discussão e extrair as tarefas em uma frase

```sh
x claw '总结一下飞书群今天的讨论，把待办事项列出来'
```

Exemplo: Iniciar o serviço e conectar todos os grupos do Feishu

```sh
x claw start && x claw connect feishu:groups
```

Exemplo: Verificar o status do serviço, das conexões IM e das tarefas agendadas

```sh
x claw status
```

Exemplo: Ver os logs do serviço claw

```sh
x claw log
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x claw start](/pt-br/mod/claw/start.md) | Iniciar o serviço em segundo plano do x claw |
| [x claw stop](/pt-br/mod/claw/stop.md) | Parar o serviço em segundo plano do x claw; o bot para de receber e responder |
| [x claw restart](/pt-br/mod/claw/restart.md) | Reiniciar o serviço em segundo plano do x claw e reconectar as plataformas IM |
| [x claw service](/pt-br/mod/claw/service.md) | Gerenciar o serviço em segundo plano do x claw |
| [x claw status](/pt-br/mod/claw/status.md) | Mostrar o status do serviço de gateway |
| [x claw log](/pt-br/mod/claw/log.md) | Mostrar o log do serviço de gateway (ordenado por linha do tempo) |
| [x claw connect](/pt-br/mod/claw/connect.md) | Conectar a uma ou mais plataformas IM e ativar o canal de escuta de mensagens. Suporta várias plataformas ao mesmo tempo. |
| [x claw disconnect](/pt-br/mod/claw/disconnect.md) | Desconectar de uma ou mais plataformas IM e parar a escuta de mensagens. Suporta várias plataformas ao mesmo tempo. |
| [x claw agentrequest](/pt-br/mod/claw/agentrequest.md) | Enviar uma solicitação de mensagem ao agente de IA para que ele execute uma tarefa e responda na sessão de IM especificada. |
| [x claw weixin](/pt-br/mod/claw/weixin.md) | Ferramentas de consulta de mensagens do WeChat |
| [x claw telegram](/pt-br/mod/claw/telegram.md) | Ferramentas de consulta de mensagens do Telegram |
| [x claw feishu](/pt-br/mod/claw/feishu.md) | Ferramentas de consulta de mensagens do Feishu |
| [x claw cron](/pt-br/mod/claw/cron.md) | Gerenciamento de tarefas agendadas (encapsula x cron) |
| [x claw harness](/pt-br/mod/claw/harness.md) | Mostrar ou trocar o harness de agente padrão usado pelo claw (ex.: claude, codex, kimi-cli). |
| [x claw manager](/pt-br/mod/claw/manager.md) | Subcomando padrão do x claw. Converse com o administrador principal para gerenciar plataformas IM, histórico de chat e tarefas agendadas. |
| [x claw workspace](/pt-br/mod/claw/workspace.md) | Verificar e atualizar manualmente os modelos do espaço de trabalho |
| [x claw init](/pt-br/mod/claw/init.md) | Inicializa a configuração do agente de IA necessária ao claw (executa x agent init internamente) |
| [x claw qywx](/pt-br/mod/claw/qywx.md) | Ferramentas de consulta de mensagens do Qywx |
