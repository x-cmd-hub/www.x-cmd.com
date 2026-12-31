---
url: /pt-br/mod/claw/weixin.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> weixin

Ferramentas de consulta de mensagens do WeChat

## Exemplo

Cenário: Enviar uma mensagem de texto para o chat do Weixin com o chatid mychatid

```sh
x claw weixin send --chatid mychatid --text 'hello'
```

Cenário: Revisar em lote as mensagens da linha 100 a 200 para o chatid mychatid

```sh
x claw weixin get-msg mychatid 100:200
```

Cenário: Após processar 100 mensagens, atualizar o deslocamento de leitura deste chatid

```sh
x claw weixin update-offset mychatid 100
```

Cenário: Obter a contagem de não lidas do chatid para decidir se deve iniciar um Agente

```sh
x claw weixin unread-count mychatid
```

Cenário: Leitura condicional — buscar mensagens somente quando houver não lidas detectadas (has-unread usa o código de saída 0/1)

```sh
if x claw weixin has-unread mychatid; then
    x claw weixin recent-msg mychatid
fi

```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x claw weixin send](#x-claw-weixin-send) | Enviar mensagens de texto/imagem/arquivo/vídeo. Observação: o `x weixin bot send` subjacente ainda não oferece suporte a `--chatid`, portanto todas as mensagens ainda são enviadas por uma única conta do WeChat; `--chatid` é usado apenas pelo claw para isolar os registros enviados por chat. |
| [x claw weixin get-sent](#x-claw-weixin-get-sent) | Obter o histórico de mensagens enviadas para o chatid especificado |
| [x claw weixin get-msg](#x-claw-weixin-get-msg) | Obter mensagens por intervalo de linhas |
| [x claw weixin unread-count](#x-claw-weixin-unread-count) | Mostrar a contagem de mensagens não lidas (imprime o número em stdout) |
| [x claw weixin recent-msg](#x-claw-weixin-recent-msg) | Mostrar todas as mensagens não lidas recentes |
| [x claw weixin has-unread](#x-claw-weixin-has-unread) | Verifica se há mensagens não lidas. O código de saída 0 significa sim, 1 significa não. Sem saída em stdout; consuma o código de saída com if ou &&/&#124;&#124; nos scripts. |
| [x claw weixin update-offset](#x-claw-weixin-update-offset) | Atualizar o deslocamento de leitura para o número de linha especificado, marcando como lidas as mensagens até essa linha |


### x claw weixin send

Enviar mensagens de texto/imagem/arquivo/vídeo. Observação: o `x weixin bot send` subjacente ainda não oferece suporte a `--chatid`, portanto todas as mensagens ainda são enviadas por uma única conta do WeChat; `--chatid` é usado apenas pelo claw para isolar os registros enviados por chat.


- **Exemplo**:

Enviar uma mensagem de texto (--chatid é usado apenas pelo claw para isolamento interno de registros)

```sh
x claw weixin send --chatid <chatid> --text "Hello"
```

Enviar uma mensagem de imagem (--chatid é usado apenas pelo claw para isolamento interno de registros)

```sh
x claw weixin send --chatid <chatid> --image /path/to/image.png
```

Enviar uma mensagem de arquivo (--chatid é usado apenas pelo claw para isolamento interno de registros)

```sh
x claw weixin send --chatid <chatid> --file /path/to/file.pdf
```

Enviar uma mensagem de vídeo (--chatid é usado apenas pelo claw para isolamento interno de registros)

```sh
x claw weixin send --chatid <chatid> --video /path/to/video.mp4
```

- **Subcomando**:


| Nome | Descrição |
| ------- | ------- |
| [x claw weixin send --text](#x-claw-weixin-send-text) | Enviar uma mensagem de texto para o chat especificado |
| [x claw weixin send --image](#x-claw-weixin-send-image) | Enviar uma mensagem de imagem para o chat especificado |
| [x claw weixin send --file](#x-claw-weixin-send-file) | Enviar um arquivo para o chat especificado |
| [x claw weixin send --video](#x-claw-weixin-send-video) | Enviar uma mensagem de vídeo para o chat especificado |


### x claw weixin send --text

Enviar uma mensagem de texto para o chat especificado


- **Exemplo**:

Enviar uma mensagem de texto para o chat especificado

```sh
x claw weixin send --chatid <chatid> --text "Hello"
```

- **Uso**:

```sh
x claw weixin send --text [OPTIONS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Conteúdo da mensagem de texto |


- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | ID de chat do Weixin |


### x claw weixin send --image

Enviar uma mensagem de imagem para o chat especificado


- **Exemplo**:

Enviar uma mensagem de imagem para o chat especificado

```sh
x claw weixin send --chatid <chatid> --image /path/to/image.png
```

- **Uso**:

```sh
x claw weixin send --image [OPTIONS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do arquivo de imagem |


- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | ID de chat do Weixin |


### x claw weixin send --file

Enviar um arquivo para o chat especificado


- **Exemplo**:

Enviar um arquivo para o chat especificado

```sh
x claw weixin send --chatid <chatid> --file /path/to/file.pdf
```

- **Uso**:

```sh
x claw weixin send --file [OPTIONS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do arquivo |


- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | ID de chat do Weixin |


### x claw weixin send --video

Enviar uma mensagem de vídeo para o chat especificado


- **Exemplo**:

Enviar uma mensagem de vídeo para o chat especificado

```sh
x claw weixin send --chatid <chatid> --video /path/to/video.mp4
```

- **Uso**:

```sh
x claw weixin send --video [OPTIONS] <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho do arquivo de vídeo |


- **Opção**:


| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | ID de chat do Weixin |


### x claw weixin get-sent

Obter o histórico de mensagens enviadas para o chatid especificado


- **Uso**:

```sh
x claw weixin get-sent <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de chat do Weixin |


### x claw weixin get-msg

Obter mensagens por intervalo de linhas


- **Uso**:

```sh
x claw weixin get-msg <#1> <#2> <#3>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de chat do Weixin |
| `#2` | Intervalo de linhas (por exemplo 100:200) ou linha inicial |
| `#3` | Número da linha final (opcional, usado com a linha inicial) |


### x claw weixin unread-count

Mostrar a contagem de mensagens não lidas (imprime o número em stdout)


- **Uso**:

```sh
x claw weixin unread-count <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de chat do Weixin |


### x claw weixin recent-msg

Mostrar todas as mensagens não lidas recentes


- **Uso**:

```sh
x claw weixin recent-msg <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de chat do Weixin |


### x claw weixin has-unread

Verifica se há mensagens não lidas. O código de saída 0 significa sim, 1 significa não. Sem saída em stdout; consuma o código de saída com if ou &&/&#124;&#124; nos scripts.


- **Exemplo**:

Cenário: Consultar e ler somente quando houver não lidas, evitando execuções vazias

```sh
if x claw weixin has-unread mychatid; then
    x claw weixin recent-msg mychatid
fi

```

- **Uso**:

```sh
x claw weixin has-unread <#1>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de chat do Weixin |


### x claw weixin update-offset

Atualizar o deslocamento de leitura para o número de linha especificado, marcando como lidas as mensagens até essa linha


- **Exemplo**:

Cenário: Marcar como lidas as primeiras 100 mensagens do chatid; na próxima vez começar da 101

```sh
x claw weixin update-offset mychatid 100
```

- **Uso**:

```sh
x claw weixin update-offset <#1> <#2>
```

- **Argumento**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | ID de chat do Weixin |
| `#2` | O número de linha para o qual atualizar o deslocamento |
