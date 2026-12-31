---
url: /pt-br/mod/tailer/test.md
---
# x tailer test

Testar o desempenho de vazão e latência do tailer

## Exemplo

Exemplo: teste padrão com 10000 mensagens

```sh
x tailer test
```

Exemplo: testar 50000 mensagens

```sh
x tailer test --count 50000
```

Exemplo: definir o limiar de GC em 20000 mensagens

```sh
x tailer test --gc 20000
```

Exemplo: definir o tamanho de escrita em lote como 500 mensagens

```sh
x tailer test --batch-size 500
```

Exemplo: usar /tmp/tailer_test como diretório de teste

```sh
x tailer test --dir /tmp/tailer_test
```

Exemplo: executar o remetente em um contêiner Docker

```sh
x tailer test --docker
```

Exemplo: testar com a imagem bash:3

```sh
x tailer test --docker --docker-image bash:3
```

Exemplo: testar com a imagem bash:3 e o shell bash

```sh
x tailer test --docker --docker-image bash:3 --docker-shell bash
```

## Uso

```sh
x tailer test [OPTIONS] [FLAGS]
```

## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--count` |  | Número de mensagens a enviar, padrão 10000 |
| `--dir` |  | Caminho do diretório de teste, padrão ./.tmp |
| `--batch-size` |  | Tamanho do lote ao gravar no arquivo de latência, padrão 1000 |
| `--gc` |  | Limiar de GC da fila, rotaciona o arquivo de fila após processar esta quantidade de mensagens, padrão 10000 |
| `--docker-image` |  | Nome da imagem Docker, padrão ubuntu |
| `--docker-shell` |  | Shell a usar no contêiner Docker, padrão bash |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--docker` | Executar o remetente em um contêiner Docker |
