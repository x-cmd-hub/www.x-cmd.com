---
url: /pt-pt/mod/claw/cookbook-5.md
---

# Conectar o Telegram ao AI Agent

O `x telegram` dá acesso a bots do Telegram. Com o `x claw`, tu interages com AI Agents direto do Telegram.

## Criar o bot no Telegram

1. Adiciona o canal [BotFather](https://t.me/botfather)

2. Envia o comando /newbot e segue as prompts para definir o nome e o username do bot (precisa de terminar com "bot").
- Depois de criar, o BotFather fornecerá um API Token. Copia e guarda.

![BotFather](/pt-pt/image/mod/openclaw.5_1.webp)

## Configuração inicial

Configura o token:

```bash
x telegram init
```

## Iniciar o serviço

```bash
x telegram bot service start
```

O serviço executa em segundo plano.

## Iniciar o Claw

```bash
x claw start
```

## Começar a usar

Envia uma mensagem ao bot no Telegram. O `x claw` recebe, processa e responde automaticamente pelo Claude Code.
