---
url: /pt-br/mod/tailer/run.md
---
# x tailer run

Iniciar o ouvinte da fila de mensagens, ler e processar mensagens continuamente

## Uso

```sh
x tailer run [OPTIONS] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho da pasta da fila de mensagens |


## Opção

| Nome, abreviação | Padrão | Descrição |
| ------- | ------- | ------- |
| `--gc` |  | Limiar de coleta de lixo, rotaciona o arquivo de fila após processar esta quantidade de mensagens |
