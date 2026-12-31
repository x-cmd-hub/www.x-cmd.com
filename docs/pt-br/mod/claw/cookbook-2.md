---
url: /pt-br/mod/claw/cookbook-2.md
---

# Conectar o AI Agent ao Feishu

Ao integrar IA com o Feishu, muitos desenvolvedores esbarram num problema comum: as soluções existentes (como o openclaw) costumam exigir que você vincule o bot ao motor de Agent embutido delas para processar as mensagens. Mas, se o seu fluxo de trabalho depende de motores locais como Claude Code, Cursor ou Codex, essa vinculação forçada vira uma limitação.

O conjunto de ferramentas `x claw` + `x feishu` oferecido pelo **`x-cmd`** resolve esse problema: você decide como receber as mensagens do Feishu e qual motor de IA (Claude / Codex / Kimi / Gemini) as processa — **você tem controle total**.

## Conectar com o chat privado do Feishu

Os passos a seguir integram o AI Agent ao chat privado do Feishu, transformando o Agent no seu assistente pessoal de IA — converse com ele direto no Feishu e tenha ajuda a qualquer hora.

### Etapa 1: entrar no Feishu e configurar o bot

Rode o comando a seguir e escaneie o QR code para entrar no Feishu:

```bash
x feishu login
```

<img src="/image/mod/claw.2_1.webp" alt="feishu login" style="max-width: 400px; width: 100%;" />

Depois de escanear o QR code com o app do Feishu, você verá as opções:

- **Selecionar bot existente**: se você já criou um bot do Feishu antes, pode selecioná-lo diretamente
- **Criar novo bot**: escolha esta opção no primeiro uso, e o sistema criará automaticamente um bot do Feishu

Depois do login bem-sucedido, as credenciais do bot (app_id e app_secret) são salvas automaticamente, e o bot envia uma mensagem para você obter o id do chat privado (necessário para iniciar o serviço de monitoramento do chat privado).

### Etapa 2: configurar o AI Agent

Rode o comando de configuração interativo e selecione a ferramenta de Agent que quer usar:

```bash
x agent init
```

- **Configuração existente**: se você já configurou o Claude Code ou o Codex antes, pode selecioná-lo diretamente na lista
- **Configuração inicial**: no primeiro uso, tomando "Claude Code + Minimax" como exemplo, basta selecionar `claude-minimax` na interface TUI aberta pelo x-cmd, digitar sua API Key e pressionar Enter para concluir a configuração rapidamente

### Etapa 3: conectar ao Feishu

Depois de concluir a configuração acima, inicie o serviço `claw` com o comando a seguir para fazer a ponte entre as mensagens do Feishu e o AI Agent escolhido:

```bash
x claw start --feishu
```

Depois de conectar com sucesso, você pode conversar direto na janela de chat privado do Feishu, deixando o Agent como seu assistente pessoal para as tarefas do dia a dia.

## Perguntas frequentes (FAQ)

### Q: Por que a IA às vezes demora para responder?

Isso acontece porque o x feishu usa um mecanismo de **polling adaptativo**. Para não bater nos limites de taxa da API do Feishu e otimizar o uso de recursos, o x feishu ajusta dinamicamente o intervalo de polling das mensagens com base na atividade recente de cada grupo:

| Atividade do grupo | Tempo desde a última mensagem | Intervalo de polling |
| --- | --- | --- |
| Ativo | Até 1 minuto | 2 segundos |
| Normal | Até 5 minutos | 10 segundos |
| Inativo | Mais de 5 minutos | 30 segundos |
