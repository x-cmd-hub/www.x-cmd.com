---
url: /pt-pt/mod/claw/cookbook-2.md
---

# Conectar o AI Agent ao Feishu

Ao integrar IA com o Feishu, muitos desenvolvedores esbarram num problema comum: as soluções existentes (como o openclaw) costumam exigir que tu vincules o bot ao motor de Agent embebido delas para processar as mensagens. Mas, se o teu fluxo de trabalho depende de motores locais como Claude Code, Cursor ou Codex, essa vinculação forçada vira uma limitação.

O conjunto de ferramentas `x claw` + `x feishu` oferecido pelo **`x-cmd`** resolve esse problema: tu decides como receber as mensagens do Feishu e qual motor de IA (Claude / Codex / Kimi / Gemini) as processa — **tu tens controlo total**.

## Conectar com o chat privado do Feishu

Os passos a seguir integram o AI Agent ao chat privado do Feishu, transformando o Agent no teu assistente pessoal de IA — converse com ele direto no Feishu e fica com ajuda a qualquer hora.

### Etapa 1: entrar no Feishu e configurar o bot

Executa o comando a seguir e lê o QR code para entrar no Feishu:

```bash
x feishu login
```

<img src="/image/mod/claw.2_1.webp" alt="feishu login" style="max-width: 400px; width: 100%;" />

Depois de ler o QR code com o app do Feishu, tu verás as opções:

- **Selecionar bot existente**: se tu já criaste um bot do Feishu antes, pode selecioná-lo diretamente
- **Criar novo bot**: escolhe esta opção no primeiro uso, e o sistema criará automaticamente um bot do Feishu

Depois do login bem-sucedido, as credenciais do bot (app_id e app_secret) são salvas automaticamente, e o bot envia uma mensagem para obteres o id do chat privado (necessário para iniciar o serviço de monitorização do chat privado).

### Etapa 2: configurar o AI Agent

Executa o comando de configuração interativo e seleciona a ferramenta de Agent que quer usar:

```bash
x agent init
```

- **Configuração existente**: se tu já configuraste o Claude Code ou o Codex antes, pode selecioná-lo diretamente na lista
- **Configuração inicial**: no primeiro uso, tomando "Claude Code + Minimax" como exemplo, basta selecionar `claude-minimax` na interface TUI aberta pelo x-cmd, digitar a tua API Key e pressionar Enter para concluir a configuração rapidamente

### Etapa 3: conectar ao Feishu

Depois de concluir a configuração acima, inicia o serviço `claw` com o comando a seguir para fazer a ponte entre as mensagens do Feishu e o AI Agent escolhido:

```bash
x claw start --feishu
```

Depois de conectar com sucesso, tu podes conversar direto na janela de chat privado do Feishu, deixando o Agent como o teu assistente pessoal para as tarefas do dia a dia.

## Perguntas frequentes (FAQ)

### Q: Por que a IA às vezes demora para responder?

Isso acontece porque o x feishu usa um mecanismo de **polling adaptativo**. Para não bater nos limites de taxa da API do Feishu e otimizar o uso de recursos, o x feishu ajusta dinamicamente o intervalo de polling das mensagens com base na atividade recente de cada grupo:

| Atividade do grupo | Tempo desde a última mensagem | Intervalo de polling |
| --- | --- | --- |
| Ativo | Até 1 minuto | 2 segundos |
| Normal | Até 5 minutos | 10 segundos |
| Inativo | Mais de 5 minutos | 30 segundos |
