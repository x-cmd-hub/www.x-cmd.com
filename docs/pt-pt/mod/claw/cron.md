---
url: /pt-pt/mod/claw/cron.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> cron

Gestão de tarefas agendadas (encapsula x cron)


::: tip 'x claw cron' encapsula o 'x cron'.
Todos os subcomandos, exceto 'add', são passados diretamente.

'add' faz uma validação básica: avisa se o comando não começar por 'x claw agentrequest'.

O espaço de nomes é gerido internamente; NÃO tentes substituí-lo.
:::

::: tip
Antes de adicionares a tua primeira tarefa, confirma o fuso horário do utilizador e usa o subcomando tz se necessário.
:::


## Exemplos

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

Exemplo: executar todos os dias às 2h um script de cópia de segurança gerado por um Agente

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

Exemplo: verificar se a expressão corresponde à hora atual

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

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x claw cron add](#x-claw-cron-add) | Adiciona uma tarefa agendada. O 2.º argumento TEM de ser uma string de comando executável. |
| [x claw cron rm](#x-claw-cron-rm) | Remover uma tarefa agendada |
| [x claw cron ls](#x-claw-cron-ls) | Listar todas as tarefas |
| [x claw cron match](#x-claw-cron-match) | Verificar se uma hora corresponde a uma expressão cron |
| [x claw cron run](#x-claw-cron-run) | Executar o daemon cron em primeiro plano |
| [x claw cron exec](#x-claw-cron-exec) | Executar diretamente o comando de uma tarefa (ignorar o agendamento, para testes) |
| [x claw cron tz](#x-claw-cron-tz) | Definir ou apresentar o fuso horário |
| [x claw cron history](#x-claw-cron-history) | Ver os detalhes de execução da tarefa (sem timestamp mostra a execução mais recente) |


### x claw cron add

Adiciona uma tarefa agendada. O 2.º argumento TEM de ser uma string de comando executável.



::: tip O 2.º argumento (comando) TEM de ser uma string executável, não um comando TTY interativo.
Para notificar o utilizador ou iniciar um Agente de IA: usa 'x claw agentrequest &lt;im&gt; &lt;chatid&gt; '&lt;msg&gt;''.

&lt;msg&gt; vai para um NOVO agente com ZERO memória, pelo que TEM de incluir: Goal, Tools, Steps, Output e Delivery.

Para tarefas autónomas (sem Agente/mensagem): usa qualquer comando executável, ex.: 'bash /path/to/agent-generated-backup.sh'.
:::

::: tip
Antes de adicionares a tua primeira tarefa, confirma o fuso horário do utilizador e usa o subcomando tz se necessário.
:::


- **Exemplos**:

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

Exemplo: executar todos os dias às 2h um script de cópia de segurança gerado por um Agente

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

- **Utilização**:

```sh
x claw cron add [FLAGS] <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Expressão cron (ex.: '0 9 * * *') |
| `#2` | Comando a executar. Normalmente 'x claw agentrequest &lt;im&gt; &lt;chatid&gt; "&lt;msg&gt;"',
para iniciar um Agente de IA e notificar o utilizador. Se não for necessário Agente/mensagem, deve ainda assim ser um comando executável (não interativo).
 |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--name` | Nome da tarefa (deve ser único) |
| `--desc` | Descrição da tarefa |
| `--once` | Executar uma vez e eliminar automaticamente após a execução |


### x claw cron rm

Remover uma tarefa agendada


- **Exemplos**:

Exemplo: remover a tarefa morning-report

```sh
x claw cron rm --name "morning-report"
```

- **Utilização**:

```sh
x claw cron rm [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--name` | Nome da tarefa |


### x claw cron ls

Listar todas as tarefas


- **Exemplos**:

Exemplo: listar todas as tarefas agendadas

```sh
x claw cron ls
```

- **Utilização**:

```sh
x claw cron ls
```

### x claw cron match

Verificar se uma hora corresponde a uma expressão cron


- **Exemplos**:

Exemplo: verificar se a expressão corresponde à hora atual

```sh
x claw cron match "0 9 * * *"
```

- **Utilização**:

```sh
x claw cron match
```

### x claw cron run

Executar o daemon cron em primeiro plano


- **Exemplos**:

Exemplo: iniciar o daemon cron em primeiro plano

```sh
x claw cron run
```

- **Utilização**:

```sh
x claw cron run
```

### x claw cron exec

Executar diretamente o comando de uma tarefa (ignorar o agendamento, para testes)


- **Exemplos**:

Exemplo: executar imediatamente a tarefa morning-report

```sh
x claw cron exec --name "morning-report"
```

- **Utilização**:

```sh
x claw cron exec [FLAGS]
```

- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--name` | Nome da tarefa |


### x claw cron tz

Definir ou apresentar o fuso horário


- **Exemplos**:

Exemplo: definir o fuso horário para Asia/Shanghai

```sh
x claw cron tz Asia/Shanghai
```

- **Utilização**:

```sh
x claw cron tz
```

### x claw cron history

Ver os detalhes de execução da tarefa (sem timestamp mostra a execução mais recente)


- **Exemplos**:

Exemplo: ver os detalhes da execução mais recente da tarefa morning-report

```sh
x claw cron history morning-report
```

Exemplo: ver os detalhes de execução de morning-report no carimbo de data/hora especificado

```sh
x claw cron history morning-report 1752300000
```

- **Utilização**:

```sh
x claw cron history <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome da tarefa |
| `#2` | Carimbo de data/hora da execução (epoch unix), omite para mostrar a execução mais recente |
