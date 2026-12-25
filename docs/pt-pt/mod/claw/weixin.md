---
url: /pt-pt/mod/claw/weixin.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> weixin

Ferramentas de consulta de mensagens do WeChat

## Exemplos

Cenário: Enviar uma mensagem de texto para a conversa do Weixin com o chatid mychatid

```sh
x claw weixin send --chatid mychatid --text 'hello'
```

Cenário: Rever em lote as mensagens da linha 100 à 200 para o chatid mychatid

```sh
x claw weixin get-msg mychatid 100:200
```

Cenário: Após processar 100 mensagens, atualizar o deslocamento de leitura deste chatid

```sh
x claw weixin update-offset mychatid 100
```

Cenário: Obter a contagem de não lidas do chatid para decidir se se deve iniciar um Agente

```sh
x claw weixin unread-count mychatid
```

Cenário: Leitura condicional — obter mensagens apenas quando forem detetadas não lidas (has-unread usa o código de saída 0/1)

```sh
if x claw weixin has-unread mychatid; then
    x claw weixin recent-msg mychatid
fi

```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x claw weixin send](#x-claw-weixin-send) | Enviar mensagens de texto/imagem/ficheiro/vídeo. Observação: o `x weixin bot send` subjacente ainda não tem suporte a `--chatid`, pelo que todas as mensagens continuam a ser enviadas por uma única conta do WeChat; `--chatid` é usado apenas pelo claw para isolar os registos enviados por conversa. |
| [x claw weixin get-sent](#x-claw-weixin-get-sent) | Obter o histórico de mensagens enviadas para o chatid especificado |
| [x claw weixin get-msg](#x-claw-weixin-get-msg) | Obter mensagens por intervalo de linhas |
| [x claw weixin unread-count](#x-claw-weixin-unread-count) | Mostrar a contagem de mensagens não lidas (imprime o número no stdout) |
| [x claw weixin recent-msg](#x-claw-weixin-recent-msg) | Mostrar todas as mensagens não lidas recentes |
| [x claw weixin has-unread](#x-claw-weixin-has-unread) | Verifica se há mensagens não lidas. O código de saída 0 significa sim, 1 significa não. Sem saída no stdout; consome o código de saída com if ou &&/&#124;&#124; nos scripts. |
| [x claw weixin update-offset](#x-claw-weixin-update-offset) | Atualizar o deslocamento de leitura para o número de linha especificado, marcando como lidas as mensagens até essa linha |


### x claw weixin send

Enviar mensagens de texto/imagem/ficheiro/vídeo. Observação: o `x weixin bot send` subjacente ainda não tem suporte a `--chatid`, pelo que todas as mensagens continuam a ser enviadas por uma única conta do WeChat; `--chatid` é usado apenas pelo claw para isolar os registos enviados por conversa.


- **Exemplos**:

Enviar uma mensagem de texto (--chatid é usado apenas pelo claw para isolamento interno de registos)

```sh
x claw weixin send --chatid <chatid> --text "Hello"
```

Enviar uma mensagem de imagem (--chatid é usado apenas pelo claw para isolamento interno de registos)

```sh
x claw weixin send --chatid <chatid> --image /path/to/image.png
```

Enviar uma mensagem de ficheiro (--chatid é usado apenas pelo claw para isolamento interno de registos)

```sh
x claw weixin send --chatid <chatid> --file /path/to/file.pdf
```

Enviar uma mensagem de vídeo (--chatid é usado apenas pelo claw para isolamento interno de registos)

```sh
x claw weixin send --chatid <chatid> --video /path/to/video.mp4
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x claw weixin send --text](#x-claw-weixin-send-text) | Enviar uma mensagem de texto para a conversa especificada |
| [x claw weixin send --image](#x-claw-weixin-send-image) | Enviar uma mensagem de imagem para a conversa especificada |
| [x claw weixin send --file](#x-claw-weixin-send-file) | Enviar um ficheiro para a conversa especificada |
| [x claw weixin send --video](#x-claw-weixin-send-video) | Enviar uma mensagem de vídeo para a conversa especificada |


### x claw weixin send --text

Enviar uma mensagem de texto para a conversa especificada


- **Exemplos**:

Enviar uma mensagem de texto para a conversa especificada

```sh
x claw weixin send --chatid <chatid> --text "Hello"
```

- **Utilização**:

```sh
x claw weixin send --text [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Conteúdo da mensagem de texto |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | ID de conversa do Weixin |


### x claw weixin send --image

Enviar uma mensagem de imagem para a conversa especificada


- **Exemplos**:

Enviar uma mensagem de imagem para a conversa especificada

```sh
x claw weixin send --chatid <chatid> --image /path/to/image.png
```

- **Utilização**:

```sh
x claw weixin send --image [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do ficheiro de imagem |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | ID de conversa do Weixin |


### x claw weixin send --file

Enviar um ficheiro para a conversa especificada


- **Exemplos**:

Enviar um ficheiro para a conversa especificada

```sh
x claw weixin send --chatid <chatid> --file /path/to/file.pdf
```

- **Utilização**:

```sh
x claw weixin send --file [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do ficheiro |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | ID de conversa do Weixin |


### x claw weixin send --video

Enviar uma mensagem de vídeo para a conversa especificada


- **Exemplos**:

Enviar uma mensagem de vídeo para a conversa especificada

```sh
x claw weixin send --chatid <chatid> --video /path/to/video.mp4
```

- **Utilização**:

```sh
x claw weixin send --video [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do ficheiro de vídeo |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | ID de conversa do Weixin |


### x claw weixin get-sent

Obter o histórico de mensagens enviadas para o chatid especificado


- **Utilização**:

```sh
x claw weixin get-sent <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de conversa do Weixin |


### x claw weixin get-msg

Obter mensagens por intervalo de linhas


- **Utilização**:

```sh
x claw weixin get-msg <#1> <#2> <#3>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de conversa do Weixin |
| `#2` | Intervalo de linhas (por exemplo 100:200) ou linha inicial |
| `#3` | Número da linha final (opcional, usado com a linha inicial) |


### x claw weixin unread-count

Mostrar a contagem de mensagens não lidas (imprime o número no stdout)


- **Utilização**:

```sh
x claw weixin unread-count <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de conversa do Weixin |


### x claw weixin recent-msg

Mostrar todas as mensagens não lidas recentes


- **Utilização**:

```sh
x claw weixin recent-msg <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de conversa do Weixin |


### x claw weixin has-unread

Verifica se há mensagens não lidas. O código de saída 0 significa sim, 1 significa não. Sem saída no stdout; consome o código de saída com if ou &&/&#124;&#124; nos scripts.


- **Exemplos**:

Cenário: Consultar e ler apenas quando houver não lidas, evitando execuções em vazio

```sh
if x claw weixin has-unread mychatid; then
    x claw weixin recent-msg mychatid
fi

```

- **Utilização**:

```sh
x claw weixin has-unread <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de conversa do Weixin |


### x claw weixin update-offset

Atualizar o deslocamento de leitura para o número de linha especificado, marcando como lidas as mensagens até essa linha


- **Exemplos**:

Cenário: Marcar como lidas as primeiras 100 mensagens do chatid; da próxima vez começar na 101

```sh
x claw weixin update-offset mychatid 100
```

- **Utilização**:

```sh
x claw weixin update-offset <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de conversa do Weixin |
| `#2` | O número de linha para o qual atualizar o deslocamento |
