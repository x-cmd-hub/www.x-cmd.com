---
url: /pt-pt/mod/claw/telegram.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> telegram

Ferramentas de consulta de mensagens do Telegram

## Exemplos

Cenário: Enviar uma mensagem de texto para a conversa do Telegram com o chatid mychatid

```sh
x claw telegram send --chatid mychatid --text 'hello'
```

Cenário: Rever em lote as mensagens da linha 100 à 200 para o chatid mychatid

```sh
x claw telegram get-msg mychatid 100:200
```

Cenário: Após processar 100 mensagens, atualizar o deslocamento de leitura deste chatid

```sh
x claw telegram update-offset mychatid 100
```

Cenário: Obter a contagem de não lidas do chatid para decidir se se deve iniciar um Agente

```sh
x claw telegram unread-count mychatid
```

Cenário: Leitura condicional — obter mensagens apenas quando forem detetadas não lidas (has-unread usa o código de saída 0/1)

```sh
if x claw telegram has-unread mychatid; then
    x claw telegram recent-msg mychatid
fi

```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x claw telegram get-msg](#x-claw-telegram-get-msg) | Obter mensagens por intervalo de linhas |
| [x claw telegram unread-count](#x-claw-telegram-unread-count) | Mostrar a contagem de mensagens não lidas (imprime o número no stdout) |
| [x claw telegram recent-msg](#x-claw-telegram-recent-msg) | Mostrar todas as mensagens não lidas recentes |
| [x claw telegram has-unread](#x-claw-telegram-has-unread) | Verifica se há mensagens não lidas. O código de saída 0 significa sim, 1 significa não. Sem saída no stdout; consome o código de saída com if ou &&/&#124;&#124; nos scripts. |
| [x claw telegram send](#x-claw-telegram-send) | Enviar mensagens de texto/imagem/ficheiro/vídeo |
| [x claw telegram update-offset](#x-claw-telegram-update-offset) | Atualizar o deslocamento de leitura para o número de linha especificado, marcando como lidas as mensagens até essa linha |


### x claw telegram get-msg

Obter mensagens por intervalo de linhas


- **Utilização**:

```sh
x claw telegram get-msg <#1> <#2> <#3>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de conversa do Telegram |
| `#2` | Intervalo de linhas (por exemplo 100:200) ou linha inicial |
| `#3` | Número da linha final (opcional, usado com a linha inicial) |


### x claw telegram unread-count

Mostrar a contagem de mensagens não lidas (imprime o número no stdout)


- **Utilização**:

```sh
x claw telegram unread-count <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de conversa do Telegram |


### x claw telegram recent-msg

Mostrar todas as mensagens não lidas recentes


- **Utilização**:

```sh
x claw telegram recent-msg <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de conversa do Telegram |


### x claw telegram has-unread

Verifica se há mensagens não lidas. O código de saída 0 significa sim, 1 significa não. Sem saída no stdout; consome o código de saída com if ou &&/&#124;&#124; nos scripts.


- **Exemplos**:

Cenário: Consultar e ler apenas quando houver não lidas, evitando execuções em vazio

```sh
if x claw telegram has-unread mychatid; then
    x claw telegram recent-msg mychatid
fi

```

- **Utilização**:

```sh
x claw telegram has-unread <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de conversa do Telegram |


### x claw telegram send

Enviar mensagens de texto/imagem/ficheiro/vídeo


- **Exemplos**:

Enviar uma mensagem de texto para a conversa especificada

```sh
x claw telegram send --chatid <chatid> --text "Hello"
```

Enviar uma mensagem de imagem para a conversa especificada

```sh
x claw telegram send --chatid <chatid> --image /path/to/image.png
```

Enviar um ficheiro para a conversa especificada

```sh
x claw telegram send --chatid <chatid> --file /path/to/file.pdf
```

Enviar uma mensagem de vídeo para a conversa especificada

```sh
x claw telegram send --chatid <chatid> --video /path/to/video.mp4
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x claw telegram send --text](#x-claw-telegram-send-text) | Enviar uma mensagem de texto para a conversa especificada |
| [x claw telegram send --image](#x-claw-telegram-send-image) | Enviar uma mensagem de imagem para a conversa especificada |
| [x claw telegram send --file](#x-claw-telegram-send-file) | Enviar um ficheiro para a conversa especificada |
| [x claw telegram send --video](#x-claw-telegram-send-video) | Enviar uma mensagem de vídeo para a conversa especificada |


### x claw telegram send --text

Enviar uma mensagem de texto para a conversa especificada


- **Exemplos**:

Enviar uma mensagem de texto para a conversa especificada

```sh
x claw telegram send --chatid <chatid> --text "Hello"
```

- **Utilização**:

```sh
x claw telegram send --text [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Conteúdo da mensagem de texto |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | ID de conversa do Telegram |


### x claw telegram send --image

Enviar uma mensagem de imagem para a conversa especificada


- **Exemplos**:

Enviar uma mensagem de imagem para a conversa especificada

```sh
x claw telegram send --chatid <chatid> --image /path/to/image.png
```

- **Utilização**:

```sh
x claw telegram send --image [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do ficheiro de imagem |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | ID de conversa do Telegram |


### x claw telegram send --file

Enviar um ficheiro para a conversa especificada


- **Exemplos**:

Enviar um ficheiro para a conversa especificada

```sh
x claw telegram send --chatid <chatid> --file /path/to/file.pdf
```

- **Utilização**:

```sh
x claw telegram send --file [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do ficheiro |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | ID de conversa do Telegram |


### x claw telegram send --video

Enviar uma mensagem de vídeo para a conversa especificada


- **Exemplos**:

Enviar uma mensagem de vídeo para a conversa especificada

```sh
x claw telegram send --chatid <chatid> --video /path/to/video.mp4
```

- **Utilização**:

```sh
x claw telegram send --video [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do ficheiro de vídeo |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | ID de conversa do Telegram |


### x claw telegram update-offset

Atualizar o deslocamento de leitura para o número de linha especificado, marcando como lidas as mensagens até essa linha


- **Exemplos**:

Cenário: Marcar como lidas as primeiras 100 mensagens do chatid; da próxima vez começar na 101

```sh
x claw telegram update-offset mychatid 100
```

- **Utilização**:

```sh
x claw telegram update-offset <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de conversa do Telegram |
| `#2` | O número de linha para o qual atualizar o deslocamento |
