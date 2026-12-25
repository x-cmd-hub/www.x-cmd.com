---
url: /pt-pt/mod/claw/qywx.md
---
# <span class="flex items-center justify-between gap-1"><span>x claw</span> <span class="text-x-brand">🔥</span></span> qywx

Ferramentas de consulta de mensagens do Qywx

## Exemplos

Cenário: Enviar uma mensagem de texto para a conversa do WeCom com o chatid mychatid

```sh
x claw qywx send --chatid mychatid --text 'hello'
```

Cenário: Rever em lote as mensagens da linha 100 à 200 para o chatid mychatid

```sh
x claw qywx get-msg mychatid 100:200
```

Cenário: Após processar 100 mensagens, atualizar o deslocamento de leitura deste chatid

```sh
x claw qywx update-offset mychatid 100
```

Cenário: Obter a contagem de não lidas do chatid para decidir se se deve iniciar um Agente

```sh
x claw qywx unread-count mychatid
```

Cenário: Leitura condicional — obter mensagens apenas quando forem detetadas não lidas (has-unread usa o código de saída 0/1)

```sh
if x claw qywx has-unread mychatid; then
    x claw qywx recent-msg mychatid
fi

```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x claw qywx get-msg](#x-claw-qywx-get-msg) | Obter mensagens por intervalo de linhas |
| [x claw qywx unread-count](#x-claw-qywx-unread-count) | Mostrar a contagem de mensagens não lidas (imprime o número no stdout) |
| [x claw qywx recent-msg](#x-claw-qywx-recent-msg) | Mostrar todas as mensagens não lidas recentes |
| [x claw qywx has-unread](#x-claw-qywx-has-unread) | Verifica se há mensagens não lidas. O código de saída 0 significa sim, 1 significa não. Sem saída no stdout; consome o código de saída com if ou &&/&#124;&#124; nos scripts. |
| [x claw qywx send](#x-claw-qywx-send) | Enviar mensagens de texto/imagem/ficheiro |
| [x claw qywx update-offset](#x-claw-qywx-update-offset) | Atualizar o deslocamento de leitura para o número de linha especificado, marcando como lidas as mensagens até essa linha |


### x claw qywx get-msg

Obter mensagens por intervalo de linhas


- **Utilização**:

```sh
x claw qywx get-msg <#1> <#2> <#3>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | chatid do WeCom |
| `#2` | Intervalo de linhas (ex.: 100:200) ou linha inicial |
| `#3` | Número da linha final (opcional, usado com a linha inicial) |


### x claw qywx unread-count

Mostrar a contagem de mensagens não lidas (imprime o número no stdout)


- **Utilização**:

```sh
x claw qywx unread-count <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | chatid do WeCom |


### x claw qywx recent-msg

Mostrar todas as mensagens não lidas recentes


- **Utilização**:

```sh
x claw qywx recent-msg <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | chatid do WeCom |


### x claw qywx has-unread

Verifica se há mensagens não lidas. O código de saída 0 significa sim, 1 significa não. Sem saída no stdout; consome o código de saída com if ou &&/&#124;&#124; nos scripts.


- **Exemplos**:

Cenário: Verificar e ler apenas quando houver não lidas, evitando execuções em vazio

```sh
if x claw qywx has-unread mychatid; then
    x claw qywx recent-msg mychatid
fi

```

- **Utilização**:

```sh
x claw qywx has-unread <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | chatid do WeCom |


### x claw qywx send

Enviar mensagens de texto/imagem/ficheiro


- **Exemplos**:

Enviar uma mensagem de texto para a conversa especificada

```sh
x claw qywx send --chatid <chatid> --text "Hello"
```

Enviar uma mensagem de imagem para a conversa especificada

```sh
x claw qywx send --chatid <chatid> --image /path/to/image.png
```

Enviar um ficheiro para a conversa especificada

```sh
x claw qywx send --chatid <chatid> --file /path/to/file.pdf
```

- **Subcomandos**:


| Nome | Descrição |
| ------- | ------- |
| [x claw qywx send --text](#x-claw-qywx-send-text) | Enviar uma mensagem de texto para a conversa especificada |
| [x claw qywx send --image](#x-claw-qywx-send-image) | Enviar uma mensagem de imagem para a conversa especificada |
| [x claw qywx send --file](#x-claw-qywx-send-file) | Enviar um ficheiro para a conversa especificada |


### x claw qywx send --text

Enviar uma mensagem de texto para a conversa especificada


- **Exemplos**:

Enviar uma mensagem de texto para a conversa especificada

```sh
x claw qywx send --chatid <chatid> --text "Hello"
```

- **Utilização**:

```sh
x claw qywx send --text [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Conteúdo da mensagem de texto |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | chatid do WeCom |


### x claw qywx send --image

Enviar uma mensagem de imagem para a conversa especificada


- **Exemplos**:

Enviar uma mensagem de imagem para a conversa especificada

```sh
x claw qywx send --chatid <chatid> --image /path/to/image.png
```

- **Utilização**:

```sh
x claw qywx send --image [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho para o ficheiro de imagem |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | chatid do WeCom |


### x claw qywx send --file

Enviar um ficheiro para a conversa especificada


- **Exemplos**:

Enviar um ficheiro para a conversa especificada

```sh
x claw qywx send --chatid <chatid> --file /path/to/file.pdf
```

- **Utilização**:

```sh
x claw qywx send --file [OPTIONS] <#1>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho para o ficheiro |


- **Opções**:


| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--chatid` &lt;chatid&gt; |  | chatid do WeCom |


### x claw qywx update-offset

Atualizar o deslocamento de leitura para o número de linha especificado, marcando como lidas as mensagens até essa linha


- **Exemplos**:

Cenário: Marcar como lidas as primeiras 100 mensagens do chatid; da próxima vez começar na 101

```sh
x claw qywx update-offset mychatid 100
```

- **Utilização**:

```sh
x claw qywx update-offset <#1> <#2>
```

- **Argumentos**:


| Argumento | Descrição |
| ------- | ------- |
| `#1` | chatid do WeCom |
| `#2` | O número de linha para o qual atualizar o deslocamento |
