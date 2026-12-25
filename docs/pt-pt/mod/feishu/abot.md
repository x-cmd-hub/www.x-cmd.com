---
url: /pt-pt/mod/feishu/abot.md
---
# x feishu abot

Enviar mensagens e gerir o serviço de escuta usando o bot inteligente do Feishu

## Exemplos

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

Mostrar o caminho do ficheiro de dados para o chat especificado

```sh
x feishu abot data which <chat_id>
```

Obter informações básicas da aplicação atual

```sh
x feishu abot info
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x feishu abot info](#x-feishu-abot-info) | Obter informações básicas da aplicação Feishu |
| [x feishu abot send](#x-feishu-abot-send) | Enviar mensagens usando o bot inteligente do Feishu |
| [x feishu abot reply](#x-feishu-abot-reply) | Responder a uma mensagem especificada usando o bot inteligente do Feishu |
| [x feishu abot reaction](#x-feishu-abot-reaction) | Gerir reações de emoji nas mensagens |
| [x feishu abot service](#x-feishu-abot-service) | Gerir o serviço de escuta do bot inteligente |
| [x feishu abot data](#x-feishu-abot-data) | Gerir ficheiros de dados do bot inteligente |


### x feishu abot info

Obter informações básicas da aplicação Feishu



::: tip app_id é o identificador único de uma aplicação do Feishu (formato: cli_xxxxx), obtido ao criar a aplicação na plataforma aberta do Feishu
Omite --appid para usar me, o que equivale a consultar a aplicação atualmente configurada

Consultar outras aplicações exige o âmbito «Get app info» (admin:app.info:readonly)
:::

::: tip open_id (predefinido) — identifica um utilizador dentro da aplicação atual; o mesmo utilizador tem open_id diferentes em aplicações diferentes
--id_type especifica o tipo de ID dos campos de utilizador na resposta (por exemplo, creator_id, owner_id)


union_id — identifica um utilizador entre as aplicações do mesmo fornecedor, útil para correlacionar o mesmo utilizador entre aplicações do mesmo fornecedor

user_id — identifica um utilizador dentro de um tenant; partilhado por todas as aplicações do tenant (requer o âmbito contact:user.employee_id:readonly)

Mantém o open_id predefinido na maioria dos casos; muda apenas quando precisares de correlacionar utilizadores entre aplicações ou tenants
:::


- **Exemplos**:

Obter informações da aplicação atual (equivalente a --appid me)

```sh
x feishu abot info
```

Obter informações de uma aplicação específica

```sh
x feishu abot info --appid <app_id>
```

- **Utilização**:

```sh
x feishu abot info [OPTIONS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--appid` &lt;app_id&gt; |  | ID da aplicação (por defeito me, a aplicação atual) |
| `--lang` &lt;lang&gt; |  | Idioma (zh_cn / en_us / ja_jp, predefinição zh_cn) |
| `--id_type` &lt;id_type&gt; |  | Tipo de ID de utilizador (open_id / union_id / user_id, predefinição open_id) |


### x feishu abot send

Enviar mensagens usando o bot inteligente do Feishu


- **Exemplos**:

Enviar mensagem de texto para o chat especificado

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

Enviar mensagem de imagem para o chat especificado

```sh
x feishu abot send --image --chatid <chat_id> /path/to/image.png
```

Enviar ficheiro para o chat especificado

```sh
x feishu abot send --file --chatid <chat_id> /path/to/file.pdf
```

Enviar um cartão Markdown a partir de um ficheiro (Markdown completo incluindo blocos de código e tabelas)

```sh
x feishu abot send --card --chatid <chat_id> -f ./README.md
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x feishu abot send --text](#x-feishu-abot-send-text) | Enviar mensagens de texto para o chat especificado |
| [x feishu abot send --image](#x-feishu-abot-send-image) | Enviar mensagens de imagem para o chat especificado |
| [x feishu abot send --file](#x-feishu-abot-send-file) | Enviar ficheiros para o chat especificado |
| [x feishu abot send --card](#x-feishu-abot-send-card) | Enviar uma mensagem de cartão Markdown (cartão interativo Feishu Schema 2.0, suporta Markdown completo incluindo blocos de código e tabelas) |


### x feishu abot send --text

Enviar mensagens de texto para o chat especificado


- **Exemplos**:

Enviar mensagem de texto para o chat especificado

```sh
x feishu abot send --text --chatid <chat_id> "Hello"
```

Com --messageid responde a essa mensagem em vez de a enviar

```sh
x feishu abot send --text --messageid <message_id> "Hello"
```

Enviar mensagem de texto e guardá-la no ficheiro de dados

```sh
x feishu abot send --text --chatid <chat_id> --fp "Hello"
```

- **Utilização**:

```sh
x feishu abot send --text [OPTIONS] [FLAGS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | ID do chat |
| `--messageid` &lt;message_id&gt; |  | ID da mensagem de destino; quando definido, envia como resposta a essa mensagem (usa a API de resposta; --chatid pode ser omitido) |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--fp` | Registar o conteúdo da mensagem enviada no ficheiro de dados |


### x feishu abot send --image

Enviar mensagens de imagem para o chat especificado


- **Exemplos**:

Enviar mensagem de imagem para o chat especificado

```sh
x feishu abot send --image --chatid <chat_id> /path/to/image.png
```

Enviar imagem e guardá-la no ficheiro de dados

```sh
x feishu abot send --image --chatid <chat_id> --fp /path/to/image.png
```

- **Utilização**:

```sh
x feishu abot send --image [OPTIONS] [FLAGS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | ID do chat |
| `--messageid` &lt;message_id&gt; |  | ID da mensagem de destino; quando definido, envia como resposta a essa mensagem (usa a API de resposta; --chatid pode ser omitido) |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--fp` | Guardar uma cópia local da imagem e registar o respetivo caminho no ficheiro de dados |


### x feishu abot send --file

Enviar ficheiros para o chat especificado


- **Exemplos**:

Enviar ficheiro para o chat especificado

```sh
x feishu abot send --file --chatid <chat_id> /path/to/file.pdf
```

Enviar ficheiro e guardá-lo no ficheiro de dados

```sh
x feishu abot send --file --chatid <chat_id> --fp /path/to/file.pdf
```

- **Utilização**:

```sh
x feishu abot send --file [OPTIONS] [FLAGS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | ID do chat |
| `--messageid` &lt;message_id&gt; |  | ID da mensagem de destino; quando definido, envia como resposta a essa mensagem (usa a API de resposta; --chatid pode ser omitido) |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--fp` | Guardar uma cópia local do ficheiro e registar o respetivo caminho no ficheiro de dados |


### x feishu abot send --card

Enviar uma mensagem de cartão Markdown (cartão interativo Feishu Schema 2.0, suporta Markdown completo incluindo blocos de código e tabelas)


- **Exemplos**:

Enviar um ficheiro Markdown como cartão (caso mais comum)

```sh
x feishu abot send --card --chatid <chat_id> -f ./README.md
```

Enviar uma string Markdown de uma só linha (negrito, links e emoji suportados)

```sh
x feishu abot send --card --chatid <chat_id> '**任务完成** ✅ 详见 [构建报告](https://github.com/x-cmd/x-cmd)'
```

Encaminhar a saída do comando a partir do stdin como corpo do cartão

```sh
git log --oneline -10 | x feishu abot send --card --chatid <chat_id> -
```

- **Utilização**:

```sh
x feishu abot send --card [OPTIONS] [FLAGS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--chatid` &lt;chat_id&gt; |  | ID do chat |
| `--messageid` &lt;message_id&gt; |  | ID da mensagem de destino; quando definido, envia como resposta a essa mensagem (usa a API de resposta; --chatid pode ser omitido) |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-f`, `--file` &lt;path&gt; | Ler o conteúdo Markdown de um ficheiro |
| `--fp` | Registar o conteúdo do cartão enviado no ficheiro de dados |
| `-j`, `--json` | Apresentar a resposta JSON em bruto da API do Feishu |


### x feishu abot reply

Responder a uma mensagem especificada usando o bot inteligente do Feishu


- **Exemplos**:

Responder à mensagem especificada

```sh
x feishu abot reply --msgid <message_id> "Hello"
```

Responder à mensagem especificada na forma de tópico

```sh
x feishu abot reply --msgid <message_id> --thread "Hello"
```

- **Utilização**:

```sh
x feishu abot reply [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Responder com conteúdo de texto (com suporte a Markdown) |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--msgid` &lt;message_id&gt; |  | ID da mensagem a que responder |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--thread` | Responder em forma de tópico |
| `-j`, `--json` | Apresentar a resposta JSON em bruto da API do Feishu |


### x feishu abot reaction

Gerir reações de emoji nas mensagens



::: tip Para os valores disponíveis de emoji_type, consulta a referência de emojis do Feishu:
https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/reference/im-v1/message-reaction/emojis-introduce

Valores comuns: SMILE, THUMBSUP, DONE, OK, HEART, etc.

add devolve um reaction_id necessário ao rm; só podes remover reações que tu próprio adicionaste
:::


- **Exemplos**:

Adiciona uma reação THUMBSUP à mensagem especificada

```sh
x feishu abot reaction add --msgid <message_id> THUMBSUP
```

Remover a reação de emoji especificada da mensagem

```sh
x feishu abot reaction rm --msgid <message_id> <reaction_id>
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x feishu abot reaction add](#x-feishu-abot-reaction-add) | Adiciona uma reação de emoji à mensagem especificada |
| [x feishu abot reaction rm](#x-feishu-abot-reaction-rm) | Remover uma reação de emoji de uma mensagem especificada |


### x feishu abot reaction add

Adiciona uma reação de emoji à mensagem especificada


- **Exemplos**:

Adiciona uma reação THUMBSUP à mensagem especificada

```sh
x feishu abot reaction add --msgid <message_id> THUMBSUP
```

Adiciona uma reação SMILE à mensagem especificada

```sh
x feishu abot reaction add --msgid <message_id> SMILE
```

- **Utilização**:

```sh
x feishu abot reaction add [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Tipo de emoji (por exemplo, SMILE, THUMBSUP, DONE) |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--msgid` &lt;message_id&gt; |  | ID da mensagem de destino |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-j`, `--json` | Apresentar a resposta JSON em bruto da API do Feishu |


### x feishu abot reaction rm

Remover uma reação de emoji de uma mensagem especificada


- **Exemplos**:

Remover a reação de emoji especificada da mensagem

```sh
x feishu abot reaction rm --msgid <message_id> <reaction_id>
```

- **Utilização**:

```sh
x feishu abot reaction rm [OPTIONS] [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID da reação a remover (devolvido por reaction add) |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--msgid` &lt;message_id&gt; |  | ID da mensagem de destino |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-j`, `--json` | Apresentar a resposta JSON em bruto da API do Feishu |


### x feishu abot service

Gerir o serviço de escuta do bot inteligente



::: tip Existem dois modos de escuta:
1. --admin — Modo de chat privado (predefinido), escuta as conversas privadas entre o criador do bot e o bot

   O primeiro arranque requer configurar o owner chat_id, nome do serviço: x-feishu-admin-listener

   Comando de configuração: x feishu --cfg chatid=&lt;chat_id&gt;
2. --group — Modo de chat de grupo

   Sem chat_id: obtém automaticamente a lista de todos os grupos e escuta cada grupo, nome do serviço: x-feishu-group-listener

   Com chat_id: escuta o grupo especificado, nome do serviço: x-feishu-group-&lt;chat_id&gt;-listener
:::

::: tip
Como obter o chat_id: página -&gt; Definições no canto superior direito -&gt; Em baixo para o encontrar
:::


- **Exemplos**:

Iniciar o serviço de escuta (modo de chat privado)

```sh
x feishu abot service start
```

Iniciar no modo de chat privado

```sh
x feishu abot service start --admin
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

Verificar o estado do serviço de escuta (modo de chat privado)

```sh
x feishu abot service status
```

Verificar o estado do serviço do modo de chat de grupo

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

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x feishu abot service start](#x-feishu-abot-service-start) | Iniciar o serviço de escuta do bot inteligente |
| [x feishu abot service stop](#x-feishu-abot-service-stop) | Parar o serviço de escuta do bot inteligente |
| [x feishu abot service restart](#x-feishu-abot-service-restart) | Reiniciar o serviço de escuta do bot inteligente |
| [x feishu abot service status](#x-feishu-abot-service-status) | Mostrar o estado do serviço de escuta do bot inteligente |
| [x feishu abot service log](#x-feishu-abot-service-log) | Mostrar os logs do serviço de escuta do bot inteligente |


### x feishu abot service start

Iniciar o serviço de escuta do bot inteligente


- **Exemplos**:

Iniciar o serviço de escuta do bot inteligente (modo de chat privado)

```sh
x feishu abot service start
```

Iniciar no modo de chat privado

```sh
x feishu abot service start --admin
```

Iniciar no modo de chat de grupo e escutar todos os grupos

```sh
x feishu abot service start --group
```

Iniciar no modo de chat de grupo e escutar as mensagens do grupo especificado

```sh
x feishu abot service start --group <chat_id>
```

- **Utilização**:

```sh
x feishu abot service start [OPTIONS] [FLAGS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--group` |  | Iniciar no modo de chat de grupo; escuta todos os grupos se chat_id não for fornecido |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--admin` | Iniciar no modo de chat privado |


### x feishu abot service stop

Parar o serviço de escuta do bot inteligente


- **Exemplos**:

Parar o serviço de escuta (modo de chat privado)

```sh
x feishu abot service stop
```

Parar o serviço de escuta no modo de chat privado

```sh
x feishu abot service stop --admin
```

Parar o serviço de escuta no modo de chat de grupo

```sh
x feishu abot service stop --group
```

Parar o serviço de escuta do grupo especificado

```sh
x feishu abot service stop --group <chat_id>
```

- **Utilização**:

```sh
x feishu abot service stop [OPTIONS] [FLAGS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--group` |  | Parar o serviço de escuta no modo de chat de grupo |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--admin` | Parar o serviço de escuta no modo de chat privado |


### x feishu abot service restart

Reiniciar o serviço de escuta do bot inteligente


- **Exemplos**:

Reiniciar o serviço de escuta (modo de chat privado)

```sh
x feishu abot service restart
```

Reiniciar no modo de chat privado

```sh
x feishu abot service restart --admin
```

Reiniciar no modo de chat de grupo

```sh
x feishu abot service restart --group
```

Reiniciar no modo de chat de grupo para o grupo especificado

```sh
x feishu abot service restart --group <chat_id>
```

- **Utilização**:

```sh
x feishu abot service restart [OPTIONS] [FLAGS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--group` |  | Reiniciar no modo de chat de grupo |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--admin` | Reiniciar no modo de chat privado |


### x feishu abot service status

Mostrar o estado do serviço de escuta do bot inteligente


- **Exemplos**:

Verificar o estado do serviço de escuta (modo de chat privado)

```sh
x feishu abot service status
```

Verificar o estado do serviço do modo de chat privado

```sh
x feishu abot service status --admin
```

Verificar o estado do serviço do modo de chat de grupo

```sh
x feishu abot service status --group
```

Verificar o estado do serviço de escuta do grupo especificado

```sh
x feishu abot service status --group <chat_id>
```

- **Utilização**:

```sh
x feishu abot service status [OPTIONS] [FLAGS]
```

- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--group` |  | Verificar o estado do serviço do modo de chat de grupo |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--admin` | Verificar o estado do serviço do modo de chat privado |


### x feishu abot service log

Mostrar os logs do serviço de escuta do bot inteligente


- **Utilização**:

```sh
x feishu abot service log [FLAGS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do chat, obtido via `x feishu group ls` |


- **Flags**:


| Nome, abreviatura | Descrição |
| ------- | ------- |
| `-n` | Mostrar as últimas n linhas |
| `-f` | Acompanhar a saída do log |


### x feishu abot data

Gerir ficheiros de dados do bot inteligente


- **Exemplos**:

Mostrar o caminho do ficheiro de dados para o chat especificado

```sh
x feishu abot data which <chat_id>
```

Apresentar os registos das mensagens enviadas

```sh
x feishu abot data get <chat_id>
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x feishu abot data get](#x-feishu-abot-data-get) | Apresentar os registos das mensagens enviadas |


### x feishu abot data get

Apresentar os registos das mensagens enviadas


- **Exemplos**:

Apresentar os registos das mensagens enviadas do chat especificado

```sh
x feishu abot data get <chat_id>
```

- **Utilização**:

```sh
x feishu abot data get <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID do chat |
