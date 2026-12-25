---
url: /pt-pt/mod/weixin/cookbook-1.md
---

# x weixin - Integração com o ClawBot do WeChat

Para desenvolvedores, os momentos que mais corroem a vontade não são corrigir bugs — é esperar.

Esperar um Agent terminar as tarefas, esperar a migração de uma base de dados de centenas de gigabytes, esperar o empacotamento de uma build painfully lenta. Ficar a conferir o tempo todo, com medo de o processo dar erro no meio do caminho.
Se tu estás a correr vários experimentos ao mesmo tempo, a pior parte é ficar a alternar entre dezenas de separadores para ver o progresso.

O `x weixin` foi feito para Agents e fluxos de trabalho automatizados. Quando os teus Agents ou operações automatizadas terminam tarefas, empurre relatórios de execução, gráficos gerados ou até capturas de ecrã de exceções direto para o teu WeChat.

![x weixin send](/pt-pt/image/mod/weixin_send.1.webp)

## Cenários típicos

Quando o teu Claude Code, Codex ou outros Agents terminarem tarefas, envia uma notificação no WeChat para ti mesmo — sem mais ficar a encarar o ecrã.

```bash
# Notificar a quar a tarefa for executada com sucesso
x weixin send --text "✅ Tarefa concluída"
```

Integra os pipelines de CI/CD para notificações em tempo real de deploy de código e de resultados de testes — colaboração de equipa mais eficiente.

```bash
# Notificar a quar o deploy for concluído com sucesso
x weixin send --text "🚀 Projeto implantado com sucesso, versão: v1.2.3"
```

## Configuração inicial

Antes de usar o `x weixin`, tu precisas autorizar a conta do bot.
Executa o comando abaixo e lê o QR code com o WeChat.

```sh
x weixin login
```

Depois do login bem-sucedido, as credenciais são salvas localmente — não é preciso entrar novamente nos usos seguintes.

![x weixin login](/pt-pt/image/mod/weixin_login.webp)

## Enviar mensagens multimídia

Além de texto, o `x weixin` tem suporte ao envio de imagens, ficheiros e vídeos.

```bash
x weixin send --image ./assets/logo.png
x weixin send --file ./reports/weekly_summary.pdf
x weixin send --video ./demo/video.mp4
```

## Escuta de mensagens: habilita interações automatizadas

O `x weixin` também implementa escuta de mensagens. Por meio de long polling, tu recebes em tempo real as mensagens enviadas ao bot, o que permite várias interações automatizadas.

```sh
x weixin listen poll
```

Depois de iniciar a escuta de mensagens, o bot monitoriza continuamente as mensagens que chegam. Com base no conteúdo da mensagem, tu podes escrever scripts para implementar respostas automáticas, disparar outras operações e muito mais.

![x weixin send](/pt-pt/image/mod/weixin_send.2.webp)

## Explora mais

O `x weixin` oferece recursos adicionais úteis:

::::ul
:::li Gestão de configuração (`--cfg`)
Gere a configuração do bot, incluindo tokens, parâmetros predefinidos e mais
:::

:::li Gestão de perfis (`--cur`)
Cria perfis de configuração separados para diferentes casos de uso
:::

:::li Envio rápido (`send`)
O `x weixin send` é um atalho para `x weixin bot send`
:::
::::
