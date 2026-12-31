---
url: /pt-br/mod/openclaw.md
---
# x openclaw

O OpenClaw é um assistente pessoal de IA que roda localmente no seu próprio dispositivo.

Este módulo oferece inicialização do ambiente com um clique, com detecção e instalação automáticas do OpenClaw e de suas dependências mais recentes.

Projeto: https://github.com/openclaw/openclaw

## Exemplo

Instalar o OpenClaw e todas as dependências necessárias para a versão mais recente.

```sh
x openclaw --install
```

Configurar o OpenClaw para integrá-lo ao WXwork

```sh
x openclaw --setup qywx
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x openclaw --install](/pt-br/mod/openclaw/--install.md) | Instalar o OpenClaw e suas dependências de ambiente mais recentes. |
| [x openclaw --uninstall](/pt-br/mod/openclaw/--uninstall.md) | Desinstalar o OpenClaw, incluindo binários, serviço de gateway, arquivos de configuração e espaço de trabalho. |
| [x openclaw --setup](/pt-br/mod/openclaw/--setup.md) | Configure rapidamente os modelos, programas de bate-papo, etc. do OpenClaw. |
| [x openclaw service](/pt-br/mod/openclaw/service.md) | Gerenciar o serviço de gateway |
