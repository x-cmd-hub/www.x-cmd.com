---
url: /pt-pt/mod/tailer/test.md
---
# x tailer test

Testar o desempenho de débito e latência do tailer

## Exemplos

Exemplo: teste predefinido com 10000 mensagens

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

Exemplo: executar o remetente num contentor Docker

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

## Utilização

```sh
x tailer test [OPTIONS] [FLAGS]
```

## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--count` |  | Número de mensagens a enviar, predefinição 10000 |
| `--dir` |  | Caminho do diretório de teste, predefinição ./.tmp |
| `--batch-size` |  | Tamanho do lote ao escrever no ficheiro de latência, predefinição 1000 |
| `--gc` |  | Limiar de GC da fila, faz a rotação do ficheiro de fila após processar esta quantidade de mensagens, predefinição 10000 |
| `--docker-image` |  | Nome da imagem Docker, predefinição ubuntu |
| `--docker-shell` |  | Shell a usar no contentor Docker, predefinição bash |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--docker` | Executar o remetente num contentor Docker |
