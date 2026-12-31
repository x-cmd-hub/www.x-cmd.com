---
url: /pt-br/mod/feishu.md
---
# x feishu

Enviar mensagens do Feishu usando x feishu.


::: tip Bot de webhook (x feishu bot)
Caso de uso: notificações unidirecionais para grupos, por exemplo, notificações de build de CI/CD (GitHub Actions), alertas de monitoramento de servidores

Configuração: https://x-cmd.com/mod/feishu/cookbook-1
:::

::: tip Bot inteligente (x feishu abot)
Caso de uso: enviar e receber mensagens através de um serviço de escuta em segundo plano, por exemplo, integrá-lo com o x claw como assistente privado de IA

A configuração inicial requer app_id e app_secret (da criação da aplicação na plataforma aberta do Feishu)

Comando de configuração: x feishu --cfg app_id=&lt;id&gt; app_secret=&lt;secret&gt;

Guia de configuração: https://open.feishu.cn/document/develop-an-echo-bot/introduction
:::

::: tip Existem dois modos de escuta:
1. --admin — Modo de chat privado (padrão),

   escuta as conversas privadas entre o criador do bot e o bot

   A primeira inicialização requer configurar o owner chat_id

   Comando de configuração: x feishu --cfg chatid=&lt;chat_id&gt;
2. --group — Modo de chat de grupo

   Sem chat_id: obtém automaticamente a lista de todos os grupos e escuta cada grupo

   Com chat_id: escuta o grupo especificado
:::

::: tip
Como obter o chat_id: página -&gt; Definições no canto superior direito -&gt; Em baixo para o encontrar
:::

::: tip Integrar o bot inteligente do Feishu com o claw como assistente privado de IA:
1. Configure app_id, app_secret e owner chat_id
2. Inicie o serviço de escuta em segundo plano do Feishu: x feishu abot service start
3. Inicie o x claw para o integrar ao Feishu: x claw start --feishu
:::


## Exemplo

Inicializar a configuração no modo interativo

```sh
x feishu init
```

Enviar mensagens do tipo texto para o grupo Feishu

```sh
x feishu send --text "x-cmd 新版本发布成功"
```

Enviar mensagens de texto usando o bot inteligente

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

Iniciar o serviço de escuta do bot inteligente (modo chat privado)

```sh
x feishu abot service start
```

Iniciar no modo chat de grupo e ouvir todos os grupos

```sh
x feishu abot service start --group
```

Iniciar no modo chat de grupo e ouvir as mensagens do grupo especificado

```sh
x feishu abot service start --group <chat_id>
```

Parar o serviço de escuta (modo chat privado)

```sh
x feishu abot service stop
```

Parar o serviço de escuta no modo chat de grupo

```sh
x feishu abot service stop --group
```

Reiniciar o serviço de escuta (modo de chat privado)

```sh
x feishu abot service restart
```

Verificar o status do serviço de escuta (modo chat privado)

```sh
x feishu abot service status
```

Ver os logs de serviço do chat especificado

```sh
x feishu abot service log <chat_id>
```

Iniciar o modo REPL interativo, executar as mensagens como comandos e retornar a saída

```sh
x feishu react --runner repl
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x feishu send](/pt-br/mod/feishu/send.md) | Enviar mensagens usando o bot de grupo do Feishu (webhook) (equivalente a `x feishu bot send`) |
| [x feishu bot](/pt-br/mod/feishu/bot.md) | Enviar mensagens usando o bot de grupo do Feishu (webhook) |
| [x feishu abot](/pt-br/mod/feishu/abot.md) | Enviar mensagens e gerenciar o serviço de escuta usando o bot inteligente do Feishu |
| [x feishu listen](/pt-br/mod/feishu/listen.md) | Escuta de sondagem longa para mensagens do Feishu |
| [x feishu group](/pt-br/mod/feishu/group.md) | Listar os grupos do Feishu, obter informações do grupo e dos membros |
| [x feishu parse](/pt-br/mod/feishu/parse.md) | Analisar as mensagens do Feishu e baixar automaticamente os arquivos de mídia |
| [x feishu react](/pt-br/mod/feishu/react.md) | Ouvir mensagens do Feishu e responder automaticamente conforme o modo especificado |
| [x feishu init](/pt-br/mod/feishu/init.md) | Inicialize a configuração usando o modo interativo |
| [x feishu login](/pt-br/mod/feishu/login.md) | Entrar para criar um bot do Feishu via leitura de código QR |
| [x feishu --cur](/pt-br/mod/feishu/--cur.md) | Gerenciamento dos valores padrão da sessão atual |
| [x feishu --cfg](/pt-br/mod/feishu/--cfg.md) | Gerenciar a configuração do Feishu |
