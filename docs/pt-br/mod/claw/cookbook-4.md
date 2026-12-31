---
url: /pt-br/mod/claw/cookbook-4.md
---

# Conectar o WeChat Work ao AI Agent

O `x qywx` dá acesso a bots do WeChat Work. Com o `x claw`, você interage com AI Agents direto do WeChat Work.

## Criar o bot do WeChat Work

1. No cliente WxWork, clique em "Workbench" - "Smart Robot", depois em "Create Robot" - "Manual Creation" e selecione o modo API para criar

![Criar o robô](/pt-br/image/mod/openclaw.8_1.webp)
![Selecionar o modo API para criar](/pt-br/image/mod/openclaw.8_2.webp)

2. Escolha criar no modo "Long Connection", obtenha o **Bot ID** e o **Secret** e guarde-os para usar depois

![Selecionar Long Connection e obter as credenciais](/pt-br/image/mod/openclaw.8_3.webp)

## Configuração inicial

Configure as credenciais:

```bash
x qywx init
```

## Iniciar o serviço

```bash
x qywx abot service start
```

O serviço roda em segundo plano.

## Iniciar o Claw

```bash
x claw start
```

## Começar a usar

Envie uma mensagem ao bot no WeChat Work. O `x claw` recebe, processa e responde automaticamente pelo Claude Code.
