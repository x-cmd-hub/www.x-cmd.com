---
url: /pt-br/mod/claw/cookbook-5.md
---

# Conectar o Telegram ao AI Agent

O `x telegram` dá acesso a bots do Telegram. Com o `x claw`, você interage com AI Agents direto do Telegram.

## Criar o bot no Telegram

1. Adicione o canal [BotFather](https://t.me/botfather)

2. Envie o comando /newbot e siga as prompts para definir o nome e o username do bot (precisa terminar com "bot").
- Depois de criar, o BotFather fornecerá um API Token. Copie e guarde.

![BotFather](/pt-br/image/mod/openclaw.5_1.webp)

## Configuração inicial

Configure o token:

```bash
x telegram init
```

## Iniciar o serviço

```bash
x telegram bot service start
```

O serviço roda em segundo plano.

## Iniciar o Claw

```bash
x claw start
```

## Começar a usar

Envie uma mensagem ao bot no Telegram. O `x claw` recebe, processa e responde automaticamente pelo Claude Code.
