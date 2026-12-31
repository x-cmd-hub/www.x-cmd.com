---
url: /pt-br/mod/weixin/cookbook-1.md
---

# x weixin - Integração com o ClawBot do WeChat

Para desenvolvedores, os momentos que mais corroem a vontade não são corrigir bugs — é esperar.

Esperar um Agent terminar as tarefas, esperar a migração de um banco de dados de centenas de gigabytes, esperar o empacotamento de uma build painfully lenta. Ficar conferindo o tempo todo, com medo de o processo dar erro no meio do caminho.
Se você está rodando vários experimentos ao mesmo tempo, a pior parte é ficar alternando entre dezenas de abas para ver o progresso.

O `x weixin` foi feito para Agents e fluxos de trabalho automatizados. Quando seus Agents ou operações automatizadas terminam tarefas, empurre relatórios de execução, gráficos gerados ou até capturas de tela de exceções direto para o seu WeChat.

![x weixin send](/pt-br/image/mod/weixin_send.1.webp)

## Cenários típicos

Quando seu Claude Code, Codex ou outros Agents terminarem tarefas, envie uma notificação no WeChat para você mesmo — sem mais ficar encarando a tela.

```bash
# Notificar quando a tarefa for executada com sucesso
x weixin send --text "✅ Tarefa concluída"
```

Integre a pipelines de CI/CD para notificações em tempo real de deploy de código e de resultados de testes — colaboração de equipe mais eficiente.

```bash
# Notificar quando o deploy for concluído com sucesso
x weixin send --text "🚀 Projeto implantado com sucesso, versão: v1.2.3"
```

## Configuração inicial

Antes de usar o `x weixin`, você precisa autorizar a conta do bot.
Rode o comando abaixo e escaneie o QR code com o WeChat.

```sh
x weixin login
```

Depois do login bem-sucedido, as credenciais são salvas localmente — não é preciso entrar novamente nos usos seguintes.

![x weixin login](/pt-br/image/mod/weixin_login.webp)

## Enviando mensagens multimídia

Além de texto, o `x weixin` suporta o envio de imagens, arquivos e vídeos.

```bash
x weixin send --image ./assets/logo.png
x weixin send --file ./reports/weekly_summary.pdf
x weixin send --video ./demo/video.mp4
```

## Escuta de mensagens: habilite interações automatizadas

O `x weixin` também implementa escuta de mensagens. Por meio de long polling, você recebe em tempo real as mensagens enviadas ao bot, o que permite várias interações automatizadas.

```sh
x weixin listen poll
```

Depois de iniciar a escuta de mensagens, o bot monitora continuamente as mensagens que chegam. Com base no conteúdo da mensagem, você pode escrever scripts para implementar respostas automáticas, disparar outras operações e muito mais.

![x weixin send](/pt-br/image/mod/weixin_send.2.webp)

## Explore mais

O `x weixin` oferece recursos adicionais úteis:

::::ul
:::li Gerenciamento de configuração (`--cfg`)
Gerencie a configuração do bot, incluindo tokens, parâmetros padrão e mais
:::

:::li Gerenciamento de perfis (`--cur`)
Crie perfis de configuração separados para diferentes casos de uso
:::

:::li Envio rápido (`send`)
O `x weixin send` é um atalho para `x weixin bot send`
:::
::::
