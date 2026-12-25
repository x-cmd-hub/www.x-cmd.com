---
url: /pt-pt/mod/tailer/run.md
---
# x tailer run

Iniciar o listener da fila de mensagens, ler e processar mensagens continuamente

## Utilização

```sh
x tailer run [OPTIONS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Caminho da pasta da fila de mensagens |


## Opções

| Nome, abreviatura | Predefinição | Descrição |
| ------- | ------- | ------- |
| `--gc` |  | Limiar de recolha de lixo, faz a rotação do ficheiro de fila após processar esta quantidade de mensagens |
