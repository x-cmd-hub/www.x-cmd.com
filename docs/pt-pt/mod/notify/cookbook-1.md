---
url: /pt-pt/mod/notify/cookbook-1.md
---

# Não apenas notificações — deixa os agentes de IA te avisarem proativamente

O teu build está a correr há horas, tu trocaste para outra janela e esqueceste de voltar. Um agente de IA está a trabalhar há minutos em segundo plano e tu não tens ideia se terminou — um comando `x notify` resolve tudo isso.

O `x notify` é uma ferramenta de notificação de desktop multiplataforma que funciona no macOS, Linux e Windows / WSL. Ele deteta o sistema automaticamente e chama o backend de notificação nativo correspondente (osascript / notify-send / PowerShell), exibindo um alerta do sistema em qualquer cenário.

Mas o valor real vai além disso — **deixar os agentes de IA te avisarem proativamente quando as tarefas terminam** — é sobre isso que o `x notify` realmente trata.

## Início rápido

### Enviar uma notificação básica

Basta passar o conteúdo da notificação. O título tem como padrão `X-CMD Notify`:

```bash
x notify "compilação concluída"
```

### Personalizar o título da notificação

Usa `--title` (ou `-t`) para definir um título que torne a notificação instantaneamente reconhecível:

```bash
x notify --title "Build" "compilação concluída"
```

### Usar um ícone personalizado

No Linux e no Windows, tu podes especificar um caminho de ícone com `--icon` (ou `-i`):

```bash
x notify --icon /usr/share/icons/Adwaita/symbolic/status/dialog-warning.svg "tarefa concluída"
```

## Deixa os agentes de IA enviarem notificações

Quando um agente de IA executa uma tarefa longa, tu não podes simplesmente ficar a olhar para o terminal o tempo todo. O agente termina silenciosamente — sem ciclo de feedback — a menos que tu peças proativamente. O `x notify` preenche essa lacuna: deixa o agente exibir uma notificação do sistema quando terminar, visível não importa em qual janela tu estejas.

Qualquer agente de IA com capacidade de execução de shell (OpenClaw, Claude Code, Cursor, Windsurf etc.) pode chamar o `x notify` diretamente — sem nenhuma configuração extra.

### OpenClaw

Adiciona uma chamada de notificação no final de uma definição de skill do OpenClaw para receber alertas automáticos quando as tarefas terminarem:

```text
Após concluir todas as etapas, executa o seguinte comando para enviar uma notificação:
x notify --title "OpenClaw" "Tarefa {task_name} concluída"
```

### Claude Code

O Claude Code tem acesso à ferramenta shell — basta dizer isso na conversa:

```text
Gere o relatório do projeto desta semana e usa o x notify para me avisar quando terminar
```

O Claude Code vai executar automaticamente `x notify --title "X-CMD Notify" "Relatório semanal gerado"` no final da tarefa.

Para mais automação, tu podes escrever regras de hook no `CLAUDE.md` para que o Claude Code envia notificações por defeito após cada tarefa longa. Tu também podes embutir a lógica de notificação diretamente nas definições de `/skill`.

## Perguntas frequentes

### Q: Por que `--icon` não funciona no macOS?

O `osascript display notification` do macOS não tem suporte a parâmetros de ícone personalizado. O `--icon` é ignorado silenciosamente no macOS. Essa flag só tem efeito no Linux (notify-send) e no Windows (PowerShell).

### Q: `notify-send` não encontrado no Linux?

O `notify-send` faz parte do pacote `libnotify`. Instala-o de acordo com a tua distribuição:

- Ubuntu/Debian: `sudo apt install libnotify-bin`
- Fedora: `sudo dnf install libnotify`
- Arch: `sudo pacman -S libnotify`

### Q: Como faço para os agentes de IA (OpenClaw / Claude Code) enviarem notificações?

Escreve os comandos `x notify` diretamente no prompt do agente ou na definição de skill. Quando o agente tem acesso à ferramenta shell, a notificação é invocada automaticamente. Uso típico:

```bash
# Encadear comandos
x claude -p "tarefa longa" && x notify --title "Agent" "done"

# Escrever direto (no prompt)
Após concluir a tarefa, execute x notify --title "Tarefa do agente" "Tarefa concluída"
```

### Q: E os caracteres especiais nas mensagens (aspas, barras invertidas)?

Não se preocupe. O `x notify` escapa automaticamente aspas e barras invertidas em `msg` e `title` para se adaptar à interface de notificação de cada plataforma. Basta passar o conteúdo bruto — nenhum tratamento manual é necessário.

### Q: Funciona sob o Windows WSL?

Sim. O `x notify` envia notificações nativas do Windows via PowerShell sob o WSL — funciona sem nenhuma configuração extra.
