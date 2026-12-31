---
url: /pt-br/mod/feishu/abot.md
---
# x feishu abot

Enviar mensagens e gerenciar o serviço de escuta usando o bot inteligente do Feishu

## Exemplo

Enviar mensagens de texto usando o bot inteligente

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

Responder a uma mensagem especificada usando o bot inteligente

```sh
x feishu abot reply --msgid <message_id> "Hello"
```

Adiciona uma reação de emoji à mensagem especificada

```sh
x feishu abot reaction add --msgid <message_id> THUMBSUP
```

Remover uma reação de emoji de uma mensagem especificada

```sh
x feishu abot reaction rm --msgid <message_id> <reaction_id>
```

Iniciar o serviço de escuta do bot inteligente

```sh
x feishu abot service start
```

Mostrar o caminho do arquivo de dados para o chat especificado

```sh
x feishu abot data which <chat_id>
```

Obter informações básicas do aplicativo atual

```sh
x feishu abot info
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x feishu abot info](#x-feishu-abot-info) | Obter informações básicas do aplicativo Feishu |
| [x feishu abot send](#x-feishu-abot-send) | Enviar mensagens usando o bot inteligente do Feishu |
| [x feishu abot reply](#x-feishu-abot-reply) | Responder a uma mensagem especificada usando o bot inteligente do Feishu |
| [x feishu abot reaction](#x-feishu-abot-reaction) | Gerenciar reações de emoji nas mensagens |
| [x feishu abot service](#x-feishu-abot-service) | Gerenciar o serviço de escuta do bot inteligente |
| [x feishu abot data](#x-feishu-abot-data) | Gerenciar arquivos de dados do bot inteligente |


### x feishu abot info

Obter informações básicas do aplicativo Feishu



::: tip app_id é o identificador único de uma aplicação do Feishu (formato: cli_xxxxx), obtido ao criar a aplicação na plataforma aberta do Feishu
Omita --appid para usar me, o que equivale a consultar a aplicação atualmente configurada

Consultar outras aplicações exige o âmbito «Get app info» (admin:app.info:readonly)
:::

::: tip open_id (padrão) — identifica um usuário dentro do aplicativo atual; o mesmo usuário tem open_id diferentes em aplicativos diferentes
--id_type especifica o tipo de ID dos campos de usuário na resposta (por exemplo, creator_id, owner_id)


union_id — identifica um usuário entre os aplicativos do mesmo fornecedor, útil para correlacionar o mesmo usuário entre aplicativos do mesmo fornecedor

user_id — identifica um usuário dentro de um tenant; compartilhado por todos os aplicativos do tenant (requer o escopo contact:user.employee_id:readonly)

Mantenha o open_id padrão na maioria dos casos; mude apenas quando precisar correlacionar usuários entre aplicativos ou tenants
:::


- **Exemplo**:

Obter informações do aplicativo atual (equivalente a --appid me)

```sh
x feishu abot info
```

Obter informações de um aplicativo específico

```sh
x feishu abot info --appid <app_id>
```

- **Uso**:

```sh
x feishu abot info [OPTIONS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--appid` &lt;app_id&gt; |  | ID do aplicativo (por padrão me, o aplicativo atual) |
| `--lang` &lt;lang&gt; |  | Idioma (zh_cn / en_us / ja_jp, padrão zh_cn) |
| `--id_type` &lt;id_type&gt; |  | Tipo de ID de usuário (open_id / union_id / user_id, padrão open_id) |


### x feishu abot send

Enviar mensagens usando o bot inteligente do Feishu


- **Exemplo**:

Enviar mensagem de texto para o chat especificado

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

Enviar mensagem de imagem para o chat especificado

```sh
x feishu abot send --image --chatid <chat_id> /path/to/image.png
```

Enviar arquivo para o chat especificado

```sh
x feishu abot send --file --chatid <chat_id> /path/to/file.pdf
```

Enviar um cartão Markdown a partir de um arquivo (Markdown completo incluindo blocos de código e tabelas)

```sh
x feishu abot send --card --chatid <chat_id> -f ./README.md
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x feishu abot send --text](#x-feishu-abot-send-text) | Enviar mensagens de texto para o chat especificado |
| [x feishu abot send --image](#x-feishu-abot-send-image) | Enviar mensagens de imagem para o chat especificado |
| [x feishu abot send --file](#x-feishu-abot-send-file) | Enviar arquivos para o chat especificado |
| [x feishu abot send --card](#x-feishu-abot-send-card) | Enviar uma mensagem de cartão Markdown (cartão interativo Feishu Schema 2.0, suporta Markdown completo incluindo blocos de código e tabelas) |


### x feishu abot send --text

Enviar mensagens de texto para o chat especificado


- **Exemplo**:

Enviar mensagem de texto para o chat especificado

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

Com --messageid responde a essa mensagem em vez de enviá-la

```sh
x feishu abot send --text --messageid <message_id> "Hello"
```

Enviar mensagem de texto e salvá-la no arquivo de dados

```sh
x feishu abot send --text --chatid <chat_id> --fp "Hello"
```

- **Uso**:

```sh
x feishu abot send --text [OPTIONS] [FLAGS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | ID do chat |
| `--messageid` &lt;message_id&gt; |  | ID da mensagem de destino; quando definido, envia como resposta a essa mensagem (usa a API de resposta; --chatid pode ser omitido) |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--fp` | Registrar o conteúdo da mensagem enviada no arquivo de dados |


### x feishu abot send --image

Enviar mensagens de imagem para o chat especificado


- **Exemplo**:

Enviar mensagem de imagem para o chat especificado

```sh
x feishu abot send --image --chatid <chat_id> /path/to/image.png
```

Enviar imagem e salvá-la no arquivo de dados

```sh
x feishu abot send --image --chatid <chat_id> --fp /path/to/image.png
```

- **Uso**:

```sh
x feishu abot send --image [OPTIONS] [FLAGS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | ID do chat |
| `--messageid` &lt;message_id&gt; |  | ID da mensagem de destino; quando definido, envia como resposta a essa mensagem (usa a API de resposta; --chatid pode ser omitido) |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--fp` | Salvar uma cópia local da imagem e registrar seu caminho no arquivo de dados |


### x feishu abot send --file

Enviar arquivos para o chat especificado


- **Exemplo**:

Enviar arquivo para o chat especificado

```sh
x feishu abot send --file --chatid <chat_id> /path/to/file.pdf
```

Enviar arquivo e salvá-lo no arquivo de dados

```sh
x feishu abot send --file --chatid <chat_id> --fp /path/to/file.pdf
```

- **Uso**:

```sh
x feishu abot send --file [OPTIONS] [FLAGS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | ID do chat |
| `--messageid` &lt;message_id&gt; |  | ID da mensagem de destino; quando definido, envia como resposta a essa mensagem (usa a API de resposta; --chatid pode ser omitido) |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--fp` | Salvar uma cópia local do arquivo e registrar seu caminho no arquivo de dados |


### x feishu abot send --card

Enviar uma mensagem de cartão Markdown (cartão interativo Feishu Schema 2.0, suporta Markdown completo incluindo blocos de código e tabelas)


- **Exemplo**:

Enviar um arquivo Markdown como cartão (caso mais comum)

```sh
x feishu abot send --card --chatid <chat_id> -f ./README.md
```

Enviar uma string Markdown de linha única (negrito, links e emoji suportados)

```sh
x feishu abot send --card --chatid <chat_id> '**任务完成** ✅ 详见 [构建报告](https://github.com/x-cmd/x-cmd)'
```

Encaminhar a saída do comando de stdin como corpo do cartão

```sh
git log --oneline -10 | x feishu abot send --card --chatid <chat_id> -
```

- **Uso**:

```sh
x feishu abot send --card [OPTIONS] [FLAGS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | ID do chat |
| `--messageid` &lt;message_id&gt; |  | ID da mensagem de destino; quando definido, envia como resposta a essa mensagem (usa a API de resposta; --chatid pode ser omitido) |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `-f`, `--file` &lt;path&gt; | Ler o conteúdo Markdown de um arquivo |
| `--fp` | Registrar o conteúdo do cartão enviado no arquivo de dados |
| `-j`, `--json` | Exibir a resposta JSON bruta da API do Feishu |


### x feishu abot reply

Responder a uma mensagem especificada usando o bot inteligente do Feishu


- **Exemplo**:

Responder à mensagem especificada

```sh
x feishu abot reply --msgid <message_id> "Hello"
```

Responder à mensagem especificada na forma de tópico

```sh
x feishu abot reply --msgid <message_id> --thread "Hello"
```

- **Uso**:

```sh
x feishu abot reply [OPTIONS] [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Responder com conteúdo de texto (com suporte a Markdown) |


- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--msgid` &lt;message_id&gt; |  | ID da mensagem a responder |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--thread` | Responder em forma de tópico |
| `-j`, `--json` | Exibir a resposta JSON bruta da API do Feishu |


### x feishu abot reaction

Gerenciar reações de emoji nas mensagens



::: tip Para os valores disponíveis de emoji_type, consulte a referência de emojis do Feishu:
https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/reference/im-v1/message-reaction/emojis-introduce

Valores comuns: SMILE, THUMBSUP, DONE, OK, HEART, etc.

add devolve um reaction_id necessário ao rm; só pode remover reações que você mesmo adicionou
:::


- **Exemplo**:

Adiciona uma reação THUMBSUP à mensagem especificada

```sh
x feishu abot reaction add --msgid <message_id> THUMBSUP
```

Remover a reação de emoji especificada da mensagem

```sh
x feishu abot reaction rm --msgid <message_id> <reaction_id>
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x feishu abot reaction add](#x-feishu-abot-reaction-add) | Adiciona uma reação de emoji à mensagem especificada |
| [x feishu abot reaction rm](#x-feishu-abot-reaction-rm) | Remover uma reação de emoji de uma mensagem especificada |


### x feishu abot reaction add

Adiciona uma reação de emoji à mensagem especificada


- **Exemplo**:

Adiciona uma reação THUMBSUP à mensagem especificada

```sh
x feishu abot reaction add --msgid <message_id> THUMBSUP
```

Adiciona uma reação SMILE à mensagem especificada

```sh
x feishu abot reaction add --msgid <message_id> SMILE
```

- **Uso**:

```sh
x feishu abot reaction add [OPTIONS] [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Tipo de emoji (por exemplo, SMILE, THUMBSUP, DONE) |


- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--msgid` &lt;message_id&gt; |  | ID da mensagem de destino |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `-j`, `--json` | Exibir a resposta JSON bruta da API do Feishu |


### x feishu abot reaction rm

Remover uma reação de emoji de uma mensagem especificada


- **Exemplo**:

Remover a reação de emoji especificada da mensagem

```sh
x feishu abot reaction rm --msgid <message_id> <reaction_id>
```

- **Uso**:

```sh
x feishu abot reaction rm [OPTIONS] [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da reação a remover (retornado por reaction add) |


- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--msgid` &lt;message_id&gt; |  | ID da mensagem de destino |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `-j`, `--json` | Exibir a resposta JSON bruta da API do Feishu |


### x feishu abot service

Gerenciar o serviço de escuta do bot inteligente



::: tip Existem dois modos de escuta:
1. --admin — Modo de chat privado (padrão), escuta as conversas privadas entre o criador do bot e o bot

   A primeira inicialização requer configurar o owner chat_id, nome do serviço: x-feishu-admin-listener

   Comando de configuração: x feishu --cfg chatid=&lt;chat_id&gt;
2. --group — Modo de chat de grupo

   Sem chat_id: obtém automaticamente a lista de todos os grupos e escuta cada grupo, nome do serviço: x-feishu-group-listener

   Com chat_id: escuta o grupo especificado, nome do serviço: x-feishu-group-&lt;chat_id&gt;-listener
:::

::: tip
Como obter o chat_id: página -&gt; Definições no canto superior direito -&gt; Em baixo para o encontrar
:::


- **Exemplo**:

Iniciar o serviço de escuta (modo chat privado)

```sh
x feishu abot service start
```

Iniciar no modo chat privado

```sh
x feishu abot service start --admin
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

Verificar o status do serviço de escuta (modo chat privado)

```sh
x feishu abot service status
```

Verificar o status do serviço do modo de chat em grupo

```sh
x feishu abot service status --group
```

Reiniciar o serviço de escuta (modo de chat privado)

```sh
x feishu abot service restart
```

Ver os logs de serviço do chat especificado

```sh
x feishu abot service log <chat_id>
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x feishu abot service start](#x-feishu-abot-service-start) | Iniciar o serviço de escuta do bot inteligente |
| [x feishu abot service stop](#x-feishu-abot-service-stop) | Parar o serviço de escuta do bot inteligente |
| [x feishu abot service restart](#x-feishu-abot-service-restart) | Reiniciar o serviço de escuta do bot inteligente |
| [x feishu abot service status](#x-feishu-abot-service-status) | Mostrar o status do serviço de escuta do bot inteligente |
| [x feishu abot service log](#x-feishu-abot-service-log) | Mostrar os logs do serviço de escuta do bot inteligente |


### x feishu abot service start

Iniciar o serviço de escuta do bot inteligente


- **Exemplo**:

Iniciar o serviço de escuta do bot inteligente (modo chat privado)

```sh
x feishu abot service start
```

Iniciar no modo chat privado

```sh
x feishu abot service start --admin
```

Iniciar no modo chat de grupo e ouvir todos os grupos

```sh
x feishu abot service start --group
```

Iniciar no modo chat de grupo e ouvir as mensagens do grupo especificado

```sh
x feishu abot service start --group <chat_id>
```

- **Uso**:

```sh
x feishu abot service start [OPTIONS] [FLAGS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--group` |  | Iniciar no modo chat de grupo; ouve todos os grupos se chat_id não for fornecido |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--admin` | Iniciar no modo chat privado |


### x feishu abot service stop

Parar o serviço de escuta do bot inteligente


- **Exemplo**:

Parar o serviço de escuta (modo chat privado)

```sh
x feishu abot service stop
```

Parar o serviço de escuta no modo chat privado

```sh
x feishu abot service stop --admin
```

Parar o serviço de escuta no modo chat de grupo

```sh
x feishu abot service stop --group
```

Parar o serviço de escuta do grupo especificado

```sh
x feishu abot service stop --group <chat_id>
```

- **Uso**:

```sh
x feishu abot service stop [OPTIONS] [FLAGS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--group` |  | Parar o serviço de escuta no modo chat de grupo |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--admin` | Parar o serviço de escuta no modo chat privado |


### x feishu abot service restart

Reiniciar o serviço de escuta do bot inteligente


- **Exemplo**:

Reiniciar o serviço de escuta (modo de chat privado)

```sh
x feishu abot service restart
```

Reiniciar no modo de chat privado

```sh
x feishu abot service restart --admin
```

Reiniciar no modo de chat em grupo

```sh
x feishu abot service restart --group
```

Reiniciar no modo de chat em grupo para o grupo especificado

```sh
x feishu abot service restart --group <chat_id>
```

- **Uso**:

```sh
x feishu abot service restart [OPTIONS] [FLAGS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--group` |  | Reiniciar no modo de chat em grupo |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--admin` | Reiniciar no modo de chat privado |


### x feishu abot service status

Mostrar o status do serviço de escuta do bot inteligente


- **Exemplo**:

Verificar o status do serviço de escuta (modo chat privado)

```sh
x feishu abot service status
```

Verificar o status do serviço do modo de chat privado

```sh
x feishu abot service status --admin
```

Verificar o status do serviço do modo de chat em grupo

```sh
x feishu abot service status --group
```

Verificar o status do serviço de escuta do grupo especificado

```sh
x feishu abot service status --group <chat_id>
```

- **Uso**:

```sh
x feishu abot service status [OPTIONS] [FLAGS]
```

- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--group` |  | Verificar o status do serviço do modo de chat em grupo |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `--admin` | Verificar o status do serviço do modo de chat privado |


### x feishu abot service log

Mostrar os logs do serviço de escuta do bot inteligente


- **Uso**:

```sh
x feishu abot service log [FLAGS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do chat, obtido via `x feishu group ls` |


- **Flag**:


| Nome, abreviação | Descrição |
| ------- | ------- |
| `-n` | Mostrar as últimas n linhas |
| `-f` | Acompanhar a saída de log |


### x feishu abot data

Gerenciar arquivos de dados do bot inteligente


- **Exemplo**:

Mostrar o caminho do arquivo de dados para o chat especificado

```sh
x feishu abot data which <chat_id>
```

Exibir os registros das mensagens enviadas

```sh
x feishu abot data get <chat_id>
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x feishu abot data get](#x-feishu-abot-data-get) | Exibir os registros das mensagens enviadas |


### x feishu abot data get

Exibir os registros das mensagens enviadas


- **Exemplo**:

Exibir os registros das mensagens enviadas do chat especificado

```sh
x feishu abot data get <chat_id>
```

- **Uso**:

```sh
x feishu abot data get <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do chat |
