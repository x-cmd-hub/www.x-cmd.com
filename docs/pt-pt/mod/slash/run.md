---
url: /pt-pt/mod/slash/run.md
---
# x slash run

Executar o slash command especificado através de x agent request

## Exemplos

Exemplo: executar review com uma descrição

```sh
x slash run review "Check the changes in this PR"
```

Exemplo: executar diretamente com uma frase descritiva

```sh
/review "Check the changes in this PR"
```

Exemplo: apresentar os metadados de review

```sh
/review --info
```

Exemplo: apresentar o conteúdo completo de review

```sh
/review --cat
```

## Utilização

```sh
x slash run [FLAGS] <#1>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Nome do slash command |


## Flags

| Nome, abreviatura | Descrição |
| ------- | ------- |
| `--info` | Apresentar os metadados do slash command sem o executar |
| `--cat` | Apresentar o conteúdo completo do slash command sem o executar |
| `--debug` | Ativar o modo de depuração e apresentar em tempo real a análise JSON e os registos de eventos |
| `--quick` | o mais rapidamente possível, reduzindo o processo de raciocínio |
