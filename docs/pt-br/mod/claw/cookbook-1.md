---
url: /pt-br/mod/claw/cookbook-1.md
---

# Coloque o Claude Code no seu WeChat — deixe a IA trabalhar por você a qualquer hora

Comparado ao openclaw, o `x claw` tem três vantagens significativas:

- **Leve e eficiente**: escrito em bash puro, ocupa pouco espaço e não exige dependências — instala rápido em servidores e contêineres
- **Seguro**: nenhuma porta de rede exposta, sem precisar configurar firewall — elimina os riscos de segurança que viriam da origem
- **Compatível com assinaturas oficiais**: use Claude Code, Gemini CLI, Codex e outros planos oficiais com segurança, sem risco de banimento da conta

## Início rápido

### Etapa 1: conectar ao WeChat

```bash
x weixin login
```

![login no WeChat](/pt-br/image/mod/claw.1_2.webp)

Aparecerá um QR code — escaneie com o WeChat para conectar.

### Etapa 2: iniciar o Claw

```bash
x claw start
```

### Etapa 3: começar a usar

Basta enviar uma mensagem ao Claude Code no WeChat, e o `x claw` vai receber, processar e responder automaticamente.

![execução](/pt-br/image/mod/claw.1_3.webp)

## Perguntas frequentes (FAQ)

### Q: E se o serviço for interrompido sem aviso?

O `x claw` tem um mecanismo de reconexão automática embutido — ele volta a receber as mensagens perdidas assim que o serviço se recupera, sem perda de dados.

### Q: Como vejo os registros de trabalho da IA?

O `x claw` salva cada conversa e resultado de trabalho em arquivos Markdown no diretório `memory/` do seu workspace local — navegue quando quiser para consultar o histórico.

### Q: Usar o Claude Code ou outras assinaturas oficiais pode banir minha conta?

Não. O `x claw` invoca o Claude Code, o Gemini CLI, o Codex e outros comandos oficiais instalados localmente para executar as tarefas — isso constitui uso normal dessas ferramentas oficiais e não viola os acordos de assinatura.

### Q: Como configuro o Claude Code para usar outros modelos?

Se quiser que o Claude Code use **DeepSeek V4** ou outros modelos, veja o [guia de integração](/pt-br/mod/claude/cookbook-5.md).

### Q: Como troco para o Codex ou o Kimi CLI como motor do Agent?

Rode o comando de configuração interativo:

```bash
x agent init
```

Siga as prompts para selecionar o motor desejado e concluir a troca.
