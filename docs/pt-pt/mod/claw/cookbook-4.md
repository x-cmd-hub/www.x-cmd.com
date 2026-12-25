---
url: /pt-pt/mod/claw/cookbook-4.md
---

# Conectar o WeChat Work ao AI Agent

O `x qywx` dá acesso a bots do WeChat Work. Com o `x claw`, tu interages com AI Agents direto do WeChat Work.

## Criar o bot do WeChat Work

1. No cliente WxWork, clica em "Workbench" - "Smart Robot", depois em "Create Robot" - "Manual Creation" e seleciona o modo API para criar

![Criar o robô](/pt-pt/image/mod/openclaw.8_1.webp)
![Selecionar o modo API para criar](/pt-pt/image/mod/openclaw.8_2.webp)

2. Escolhe criar no modo "Long Connection", obtém o **Bot ID** e o **Secret** e guarda-os para usar depois

![Selecionar Long Connection e obter as credenciais](/pt-pt/image/mod/openclaw.8_3.webp)

## Configuração inicial

Configura as credenciais:

```bash
x qywx init
```

## Iniciar o serviço

```bash
x qywx abot service start
```

O serviço executa em segundo plano.

## Iniciar o Claw

```bash
x claw start
```

## Começar a usar

Envia uma mensagem ao bot no WeChat Work. O `x claw` recebe, processa e responde automaticamente pelo Claude Code.
