---
url: /pt-pt/mod/openclaw.md
---
# x openclaw

O OpenClaw é um assistente pessoal de IA que é executado localmente no teu próprio dispositivo.

Este módulo oferece inicialização do ambiente com um clique, com deteção e instalação automáticas do OpenClaw e das suas dependências mais recentes.

Projeto: https://github.com/openclaw/openclaw

## Exemplos

Instalar o OpenClaw e todas as dependências necessárias para a versão mais recente.

```sh
x openclaw --install
```

Configurar o OpenClaw para integrá-lo ao WXwork

```sh
x openclaw --setup qywx
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x openclaw --install](/pt-pt/mod/openclaw/--install.md) | Instalar o OpenClaw e as suas dependências de ambiente mais recentes. |
| [x openclaw --uninstall](/pt-pt/mod/openclaw/--uninstall.md) | Desinstalar o OpenClaw, incluindo binários, serviço de gateway, ficheiros de configuração e espaço de trabalho. |
| [x openclaw --setup](/pt-pt/mod/openclaw/--setup.md) | Configura rapidamente os modelos, programas de chat, etc. do OpenClaw. |
| [x openclaw service](/pt-pt/mod/openclaw/service.md) | Gerir o serviço de gateway |
