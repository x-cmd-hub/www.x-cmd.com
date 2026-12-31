---
url: /pt-br/mod/slash/run.md
---
# x slash run

Executar o slash command especificado via x agent request

## Exemplo

Exemplo: executar review com uma descrição

```sh
x slash run review "Check the changes in this PR"
```

Exemplo: executar diretamente com uma frase descritiva

```sh
/review "Check the changes in this PR"
```

Exemplo: exibir os metadados de review

```sh
/review --info
```

Exemplo: exibir o conteúdo completo de review

```sh
/review --cat
```

## Uso

```sh
x slash run [FLAGS] <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do slash command |


## Flag

| Nome, abreviação | Descrição |
| ------- | ------- |
| `--info` | Exibir os metadados do slash command sem executá-lo |
| `--cat` | Exibir o conteúdo completo do slash command sem executá-lo |
| `--debug` | Ativar o modo de depuração e exibir a análise JSON e os registros de eventos em tempo real |
| `--quick` | o mais rápido possível, reduzindo o processo de raciocínio |
