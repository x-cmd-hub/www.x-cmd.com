---
url: /pt-br/mod/tailer.md
---
# x tailer

Estrutura de fila de mensagens para agentes.



Suporta o modo de vários escritores e um leitor para comunicação

A2A (de agente para agente).


::: tip Use run para iniciar o ouvinte e send para enviar mensagens.
Defina a variável de ambiente ___X_CMD_TAILER_HANDLE para personalizar o manipulador de mensagens.
:::


## Exemplo

Exemplo: iniciar o ouvinte da fila de mensagens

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

Exemplo: assinar a fila mymq ao diretório de assinaturas

```sh
x tailer sub /tmp/subscriptions mymq /tmp/mq
```

Exemplo: assinatura única, cancelada automaticamente após a publicação

```sh
x tailer sub --once /tmp/subscriptions mymq /tmp/mq
```

Exemplo: cancelar a assinatura de mymq

```sh
x tailer unsub /tmp/subscriptions mymq
```

Exemplo: publicar uma mensagem para todos os assinantes

```sh
x tailer pub /tmp/subscriptions
```

Exemplo: publicar apenas para assinantes únicos

```sh
x tailer pub --once /tmp/subscriptions
```

Exemplo: testar vazão e latência com 10000 mensagens

```sh
x tailer test --count 10000
```

Exemplo: executar o remetente em um contêiner Docker para teste

```sh
x tailer test --docker 10000
```

Exemplo: testar com a imagem bash:3 e o shell sh

```sh
x tailer test --docker --docker-image bash:3 --docker-shell sh 20000
```

## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x tailer run](/pt-br/mod/tailer/run.md) | Iniciar o ouvinte da fila de mensagens, ler e processar mensagens continuamente |
| [x tailer send](/pt-br/mod/tailer/send.md) | Enviar uma mensagem para a fila |
| [x tailer pending](/pt-br/mod/tailer/pending.md) | Consultar o número de mensagens pendentes na fila |
| [x tailer stop](/pt-br/mod/tailer/stop.md) | Parar um ouvinte da fila de mensagens em execução |
| [x tailer sub](/pt-br/mod/tailer/sub.md) | Assinar uma fila de mensagens |
| [x tailer unsub](/pt-br/mod/tailer/unsub.md) | Cancelar a inscrição de uma fila de mensagens |
| [x tailer pub](/pt-br/mod/tailer/pub.md) | Publicar uma mensagem para todos os assinantes |
| [x tailer test](/pt-br/mod/tailer/test.md) | Testar o desempenho de vazão e latência do tailer |
| [x tailer sublist](/pt-br/mod/tailer/sublist.md) | Listar todos os assinantes |
| [x tailer service](/pt-br/mod/tailer/service.md) | Gerenciar o serviço Gateway |
