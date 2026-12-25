---
url: /pt-pt/mod/claw.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span>

Liga a tua IA (Claude, Kimi, Codex, etc.) ao WeChat, Qywx, Feishu e Telegram.

Menciona o bot numa conversa de grupo e a IA pesquisará, programará e processará dados de forma autónoma, enviando os resultados de volta.

Basta escreveres x claw para falares com o administrador de IA — gerir plataformas, consultar o histórico de conversas e configurar tarefas agendadas.


::: tip Escreve x claw para falares com o administrador de IA — gerir plataformas IM, consultar o histórico de conversas e configurar tarefas agendadas.
x claw start inicia o serviço em segundo plano; depois usa x claw connect &lt;im&gt; para conectar uma plataforma.

x claw 'msg' para consultas rápidas ou tarefas pontuais sem entrar no modo interativo.
:::


## Exemplos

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

Exemplo: Consulta rápida ao histórico de conversas para obter um resumo

```sh
x claw '今天飞书群有什么重要消息'
```

Exemplo: Resumir uma discussão e extrair as tarefas numa frase

```sh
x claw '总结一下飞书群今天的讨论，把待办事项列出来'
```

Exemplo: Iniciar o serviço e conectar todos os grupos do Feishu

```sh
x claw start && x claw connect feishu:groups
```

Exemplo: Verificar o estado do serviço, das ligações IM e das tarefas agendadas

```sh
x claw status
```

Exemplo: Ver os logs do serviço claw

```sh
x claw log
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x claw start](/pt-pt/mod/claw/start.md) | Iniciar o serviço em segundo plano do x claw |
| [x claw stop](/pt-pt/mod/claw/stop.md) | Parar o serviço em segundo plano do x claw; o bot para de receber e responder |
| [x claw restart](/pt-pt/mod/claw/restart.md) | Reiniciar o serviço em segundo plano do x claw e voltar a conectar as plataformas IM |
| [x claw service](/pt-pt/mod/claw/service.md) | Gerir o serviço em segundo plano do x claw |
| [x claw status](/pt-pt/mod/claw/status.md) | Mostrar o estado do serviço de gateway |
| [x claw log](/pt-pt/mod/claw/log.md) | Mostrar o log do serviço de gateway (ordenado cronologicamente) |
| [x claw connect](/pt-pt/mod/claw/connect.md) | Conectar a uma ou mais plataformas IM e ativar o canal de escuta de mensagens. Tem suporte a várias plataformas em simultâneo. |
| [x claw disconnect](/pt-pt/mod/claw/disconnect.md) | Desconectar de uma ou mais plataformas IM e parar a escuta de mensagens. Tem suporte a várias plataformas em simultâneo. |
| [x claw agentrequest](/pt-pt/mod/claw/agentrequest.md) | Enviar um pedido de mensagem ao agente de IA para que ele execute uma tarefa e responda na sessão de IM especificada. |
| [x claw weixin](/pt-pt/mod/claw/weixin.md) | Ferramentas de consulta de mensagens do WeChat |
| [x claw telegram](/pt-pt/mod/claw/telegram.md) | Ferramentas de consulta de mensagens do Telegram |
| [x claw feishu](/pt-pt/mod/claw/feishu.md) | Ferramentas de consulta de mensagens do Feishu |
| [x claw cron](/pt-pt/mod/claw/cron.md) | Gestão de tarefas agendadas (encapsula x cron) |
| [x claw harness](/pt-pt/mod/claw/harness.md) | Mostrar ou trocar o harness de agente predefinido usado pelo claw (ex.: claude, codex, kimi-cli). |
| [x claw manager](/pt-pt/mod/claw/manager.md) | Subcomando predefinido do x claw. Conversa com o administrador principal para gerir plataformas IM, histórico de conversas e tarefas agendadas. |
| [x claw workspace](/pt-pt/mod/claw/workspace.md) | Verificar e atualizar manualmente os modelos do espaço de trabalho |
| [x claw init](/pt-pt/mod/claw/init.md) | Inicializa a configuração do agente de IA necessária ao claw (executa x agent init internamente) |
| [x claw qywx](/pt-pt/mod/claw/qywx.md) | Ferramentas de consulta de mensagens do Qywx |
