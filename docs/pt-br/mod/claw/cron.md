---
url: /pt-br/mod/claw/cron.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> cron

Gerenciamento de tarefas agendadas (encapsula x cron)


::: tip 'x claw cron' encapsula o 'x cron'.
Todos os subcomandos, exceto 'add', são passados diretamente.

'add' faz uma validação básica: avisa se o comando não começa com 'x claw agentrequest'.

O espaço de nomes é gerenciado internamente; NÃO tente sobrescrevê-lo.
:::

::: tip
Antes de adicionar sua primeira tarefa, confirme o fuso horário do usuário e use o subcomando tz se necessário.
:::


## Exemplo

Exemplo: enviar o relatório da manhã pelo WeChat todos os dias às 9h (a mensagem inclui Goal/Tools/Steps/Output/Delivery)

```sh
x claw cron add --name "morning-report" --desc "Morning Report" "0 9 * * *" "x claw agentrequest weixin clawbot '
  Complete the following task:
    Goal: Fetch HN top stories for morning report.
    Tools: x hn top.
    Steps:
      1) Get top 5 posts
      2) Extract title, URL, and score
      3) Format into a numbered list.
    Output: Numbered list.
    Delivery: x claw weixin send --chatid "<CHATID>" --text <result>
'

```

Exemplo: definir o fuso horário para UTC+8 (CST-8)

```sh
x claw cron tz CST-8
```

Exemplo: executar todos os dias às 2h um script de backup gerado por um Agente

```sh
x claw cron add --name "backup-daily" "0 2 * * *" "bash /path/to/agent-generated-backup.sh"
```

Exemplo: enviar todos os dias às 8h a previsão do tempo de Baiyun, Guangzhou

```sh
x claw cron add --name "weather-guangzhou" --desc "Baiyun Weather Forecast" "0 8 * * *" "x claw agentrequest weixin clawbot '
  Complete the following task:
    Goal: Get weather for Baiyun, Guangzhou and push to user.
    Tools: x wttr Baiyun,Guangzhou.
    Steps:
      1) Query weather for Baiyun, Guangzhou
      2) Summarize temperature, condition, and clothing advice
      3) Format into readable text.
    Output: Plain text weather broadcast.
    Delivery: x claw weixin send --chatid "<CHATID>" --text <result>
'

```

Exemplo: remover a tarefa morning-report

```sh
x claw cron rm --name "morning-report"
```

Exemplo: listar todas as tarefas agendadas

```sh
x claw cron ls
```

Exemplo: verificar se a expressão corresponde ao horário atual

```sh
x claw cron match "0 9 * * *"
```

Exemplo: executar imediatamente a tarefa morning-report

```sh
x claw cron exec --name "morning-report"
```

Exemplo: definir o fuso horário para Asia/Shanghai

```sh
x claw cron tz Asia/Shanghai
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x claw cron add](#x-claw-cron-add) | Adiciona uma tarefa agendada. O 2º argumento DEVE ser uma string de comando executável. |
| [x claw cron rm](#x-claw-cron-rm) | Remover uma tarefa agendada |
| [x claw cron ls](#x-claw-cron-ls) | Listar todas as tarefas |
| [x claw cron match](#x-claw-cron-match) | Verificar se um horário corresponde a uma expressão cron |
| [x claw cron run](#x-claw-cron-run) | Executar o daemon cron em primeiro plano |
| [x claw cron exec](#x-claw-cron-exec) | Executar diretamente o comando de uma tarefa (ignorar a agendamento, para testes) |
| [x claw cron tz](#x-claw-cron-tz) | Definir ou exibir o fuso horário |
| [x claw cron history](#x-claw-cron-history) | Ver os detalhes de execução da tarefa (sem timestamp mostra a execução mais recente) |


### x claw cron add

Adiciona uma tarefa agendada. O 2º argumento DEVE ser uma string de comando executável.



::: tip O 2º argumento (comando) DEVE ser uma string executável, não um comando TTY interativo.
Para notificar o usuário ou iniciar um Agente de IA: use 'x claw agentrequest &lt;im&gt; &lt;chatid&gt; '&lt;msg&gt;''.

&lt;msg&gt; vai para um NOVO agente com ZERO memória, então DEVE incluir: Goal, Tools, Steps, Output e Delivery.

Para tarefas autônomas (sem Agente/mensagem): use qualquer comando executável, ex.: 'bash /path/to/agent-generated-backup.sh'.
:::

::: tip
Antes de adicionar sua primeira tarefa, confirme o fuso horário do usuário e use o subcomando tz se necessário.
:::


- **Exemplo**:

Exemplo: enviar o relatório da manhã pelo WeChat todos os dias às 9h (a mensagem inclui Goal/Tools/Steps/Output/Delivery)

```sh
x claw cron add --name "morning-report" --desc "Morning Report" "0 9 * * *" "x claw agentrequest weixin clawbot '
  Complete the following task:
    Goal: Fetch HN top stories for morning report.
    Tools: x hn top.
    Steps:
      1) Get top 5 posts
      2) Extract title, URL, and score
      3) Format into a numbered list.
    Output: Numbered list.
    Delivery: x claw weixin send --chatid "<CHATID>" --text <result>
'

```

Exemplo: executar todos os dias às 2h um script de backup gerado por um Agente

```sh
x claw cron add --name "backup-daily" "0 2 * * *" "bash /path/to/agent-generated-backup.sh"
```

Exemplo: enviar todos os dias às 8h a previsão do tempo de Baiyun, Guangzhou

```sh
x claw cron add --name "weather-guangzhou" --desc "Baiyun Weather Forecast" "0 8 * * *" "x claw agentrequest weixin clawbot '
  Complete the following task:
    Goal: Get weather for Baiyun, Guangzhou and push to user.
    Tools: x wttr Baiyun,Guangzhou.
    Steps:
      1) Query weather for Baiyun, Guangzhou
      2) Summarize temperature, condition, and clothing advice
      3) Format into readable text.
    Output: Plain text weather broadcast.
    Delivery: x claw weixin send --chatid "<CHATID>" --text <result>
'

```

- **Uso**:

```sh
x claw cron add [FLAGS] <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Expressão cron (ex.: '0 9 * * *') |
| `#2` | Comando a executar. Normalmente 'x claw agentrequest &lt;im&gt; &lt;chatid&gt; "&lt;msg&gt;"',
para iniciar um Agente de IA e notificar o usuário. Se não for necessário Agente/mensagem, ainda deve ser um comando executável (não interativo).
 |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--name` | Nome da tarefa (deve ser único) |
| `--desc` | Descrição da tarefa |
| `--once` | Executar uma vez e excluir automaticamente após a execução |


### x claw cron rm

Remover uma tarefa agendada


- **Exemplo**:

Exemplo: remover a tarefa morning-report

```sh
x claw cron rm --name "morning-report"
```

- **Uso**:

```sh
x claw cron rm [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--name` | Nome da tarefa |


### x claw cron ls

Listar todas as tarefas


- **Exemplo**:

Exemplo: listar todas as tarefas agendadas

```sh
x claw cron ls
```

- **Uso**:

```sh
x claw cron ls
```

### x claw cron match

Verificar se um horário corresponde a uma expressão cron


- **Exemplo**:

Exemplo: verificar se a expressão corresponde ao horário atual

```sh
x claw cron match "0 9 * * *"
```

- **Uso**:

```sh
x claw cron match
```

### x claw cron run

Executar o daemon cron em primeiro plano


- **Exemplo**:

Exemplo: iniciar o daemon cron em primeiro plano

```sh
x claw cron run
```

- **Uso**:

```sh
x claw cron run
```

### x claw cron exec

Executar diretamente o comando de uma tarefa (ignorar a agendamento, para testes)


- **Exemplo**:

Exemplo: executar imediatamente a tarefa morning-report

```sh
x claw cron exec --name "morning-report"
```

- **Uso**:

```sh
x claw cron exec [FLAGS]
```

- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--name` | Nome da tarefa |


### x claw cron tz

Definir ou exibir o fuso horário


- **Exemplo**:

Exemplo: definir o fuso horário para Asia/Shanghai

```sh
x claw cron tz Asia/Shanghai
```

- **Uso**:

```sh
x claw cron tz
```

### x claw cron history

Ver os detalhes de execução da tarefa (sem timestamp mostra a execução mais recente)


- **Exemplo**:

Exemplo: ver os detalhes da execução mais recente da tarefa morning-report

```sh
x claw cron history morning-report
```

Exemplo: ver os detalhes de execução de morning-report no carimbo de data/hora especificado

```sh
x claw cron history morning-report 1752300000
```

- **Uso**:

```sh
x claw cron history <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da tarefa |
| `#2` | Carimbo de data/hora da execução (epoch unix), omita para mostrar a execução mais recente |
