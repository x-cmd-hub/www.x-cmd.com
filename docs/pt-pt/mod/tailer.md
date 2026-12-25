---
url: /pt-pt/mod/tailer.md
---
# x tailer

Framework de fila de mensagens para agentes.



Suporta o modo de vários escritores e um leitor para comunicação

A2A (de agente para agente).


::: tip Usa run para iniciar o listener e send para enviar mensagens.
Define a variável de ambiente ___X_CMD_TAILER_HANDLE para personalizar o handler de mensagens.
:::


## Exemplos

Exemplo: iniciar o listener da fila de mensagens

```sh
x tailer run /tmp/mq
```

Exemplo: enviar uma mensagem para a fila

```sh
x tailer send /tmp/mq "hello world"
```

Exemplo: definir o limiar de GC em 20000 mensagens

```sh
x tailer run --gc 20000 /tmp/mq
```

Exemplo: consultar o número de mensagens pendentes

```sh
x tailer pending /tmp/mq
```

Exemplo: subscrever a fila mymq no diretório de subscrições

```sh
x tailer sub /tmp/subscriptions mymq /tmp/mq
```

Exemplo: subscrição única, cancelada automaticamente após a publicação

```sh
x tailer sub --once /tmp/subscriptions mymq /tmp/mq
```

Exemplo: cancelar a subscrição de mymq

```sh
x tailer unsub /tmp/subscriptions mymq
```

Exemplo: publicar uma mensagem para todos os subscritores

```sh
x tailer pub /tmp/subscriptions
```

Exemplo: publicar apenas para subscritores únicos

```sh
x tailer pub --once /tmp/subscriptions
```

Exemplo: testar débito e latência com 10000 mensagens

```sh
x tailer test --count 10000
```

Exemplo: executar o remetente num contentor Docker para teste

```sh
x tailer test --docker 10000
```

Exemplo: testar com a imagem bash:3 e a shell sh

```sh
x tailer test --docker --docker-image bash:3 --docker-shell sh 20000
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x tailer run](/pt-pt/mod/tailer/run.md) | Iniciar o listener da fila de mensagens, ler e processar mensagens continuamente |
| [x tailer send](/pt-pt/mod/tailer/send.md) | Enviar uma mensagem para a fila |
| [x tailer pending](/pt-pt/mod/tailer/pending.md) | Consultar o número de mensagens pendentes na fila |
| [x tailer stop](/pt-pt/mod/tailer/stop.md) | Parar um listener da fila de mensagens em execução |
| [x tailer sub](/pt-pt/mod/tailer/sub.md) | Subscrever uma fila de mensagens |
| [x tailer unsub](/pt-pt/mod/tailer/unsub.md) | Cancelar a subscrição de uma fila de mensagens |
| [x tailer pub](/pt-pt/mod/tailer/pub.md) | Publicar uma mensagem para todos os subscritores |
| [x tailer test](/pt-pt/mod/tailer/test.md) | Testar o desempenho de débito e latência do tailer |
| [x tailer sublist](/pt-pt/mod/tailer/sublist.md) | Listar todos os subscritores |
| [x tailer service](/pt-pt/mod/tailer/service.md) | Gerir o serviço Gateway |
