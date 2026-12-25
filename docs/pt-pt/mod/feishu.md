---
url: /pt-pt/mod/feishu.md
---
# x feishu

Enviar mensagens do Feishu usando x feishu.


::: tip Bot de webhook (x feishu bot)
Caso de uso: notificações unidirecionais para grupos, por exemplo, notificações de compilação de CI/CD (GitHub Actions), alertas de monitorização de servidores

Configuração: https://x-cmd.com/mod/feishu/cookbook-1
:::

::: tip Bot inteligente (x feishu abot)
Caso de uso: enviar e receber mensagens através de um serviço de escuta em segundo plano, por exemplo, integrá-lo com o x claw como assistente privado de IA

A configuração inicial requer app_id e app_secret (da criação da aplicação na plataforma aberta do Feishu)

Comando de configuração: x feishu --cfg app_id=&lt;id&gt; app_secret=&lt;secret&gt;

Guia de configuração: https://open.feishu.cn/document/develop-an-echo-bot/introduction
:::

::: tip Existem dois modos de escuta:
1. --admin — Modo de chat privado (predefinido),

   escuta as conversas privadas entre o criador do bot e o bot

   O primeiro arranque requer configurar o owner chat_id

   Comando de configuração: x feishu --cfg chatid=&lt;chat_id&gt;
2. --group — Modo de chat de grupo

   Sem chat_id: obtém automaticamente a lista de todos os grupos e escuta cada grupo

   Com chat_id: escuta o grupo especificado
:::

::: tip
Como obter o chat_id: página -&gt; Definições no canto superior direito -&gt; Em baixo para o encontrar
:::

::: tip Integrar o bot inteligente do Feishu com o claw como assistente privado de IA:
1. Configura app_id, app_secret e owner chat_id
2. Inicia o serviço de escuta em segundo plano do Feishu: x feishu abot service start
3. Inicia o x claw para o integrar no Feishu: x claw start --feishu
:::


## Exemplos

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

Iniciar o serviço de escuta do bot inteligente (modo de chat privado)

```sh
x feishu abot service start
```

Iniciar no modo de chat de grupo e escutar todos os grupos

```sh
x feishu abot service start --group
```

Iniciar no modo de chat de grupo e escutar as mensagens do grupo especificado

```sh
x feishu abot service start --group <chat_id>
```

Parar o serviço de escuta (modo de chat privado)

```sh
x feishu abot service stop
```

Parar o serviço de escuta no modo de chat de grupo

```sh
x feishu abot service stop --group
```

Reiniciar o serviço de escuta (modo de chat privado)

```sh
x feishu abot service restart
```

Verificar o estado do serviço de escuta (modo de chat privado)

```sh
x feishu abot service status
```

Ver os logs de serviço do chat especificado

```sh
x feishu abot service log <chat_id>
```

Iniciar o modo REPL interativo, executar as mensagens como comandos e devolver a saída

```sh
x feishu react --runner repl
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x feishu send](/pt-pt/mod/feishu/send.md) | Enviar mensagens usando o bot de grupo do Feishu (webhook) (equivalente a `x feishu bot send`) |
| [x feishu bot](/pt-pt/mod/feishu/bot.md) | Enviar mensagens usando o bot de grupo do Feishu (webhook) |
| [x feishu abot](/pt-pt/mod/feishu/abot.md) | Enviar mensagens e gerir o serviço de escuta usando o bot inteligente do Feishu |
| [x feishu listen](/pt-pt/mod/feishu/listen.md) | Escuta por long polling de mensagens do Feishu |
| [x feishu group](/pt-pt/mod/feishu/group.md) | Listar os grupos do Feishu, obter informações do grupo e dos membros |
| [x feishu parse](/pt-pt/mod/feishu/parse.md) | Analisar as mensagens do Feishu e descarregar automaticamente os ficheiros multimédia |
| [x feishu react](/pt-pt/mod/feishu/react.md) | Escutar mensagens do Feishu e responder automaticamente conforme o modo especificado |
| [x feishu init](/pt-pt/mod/feishu/init.md) | Inicializa a configuração com o modo interativo |
| [x feishu login](/pt-pt/mod/feishu/login.md) | Entrar para criar um bot do Feishu através da leitura de um código QR |
| [x feishu --cur](/pt-pt/mod/feishu/--cur.md) | Gestão dos valores predefinidos da sessão atual |
| [x feishu --cfg](/pt-pt/mod/feishu/--cfg.md) | Gerir a configuração do Feishu |
