---
url: /pt-pt/mod/scorecard.md
---
# x scorecard

O OpenSSF Scorecard é um projeto desenvolvido pela Open Source Security Foundation (OpenSSF) que automatiza a avaliação da segurança e da conformidade com as boas práticas em projetos de código aberto.

O módulo `x scorecard` procura encapsular o serviço de API do scorecard.dev em comandos mais simples para ajudar programadores e utilizadores a tirar melhor partido do Scorecard e a identificar possíveis riscos de segurança.


::: tip
Executar `x scorecard help` fornece ajuda para o comando scorecard
:::


## Exemplos

Apresentar o OpenSSF Scorecard do projeto github.com/ossf/scorecard

```sh
x scorecard info github.com/ossf/scorecard
```

Localizar projetos de código aberto suportados pelo OpenSSF Scorecard

```sh
x scorecard search
```

Abrir o relatório do OpenSSF Scorecard do projeto github.com/ossf/scorecard

```sh
x scorecard open github.com/ossf/scorecard
```

## Utilização

```sh
x scorecard [SUB_COMMAND] <#n>
```

## Argumentos

| Argumento | Descrição |
| ------- | ------- |
| `#n` | estende o subcomando ou as opções de `scorecard` |


## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x scorecard info](/pt-pt/mod/scorecard/info.md) | Apresentar o OpenSSF Scorecard de software de código aberto |
| [x scorecard search](/pt-pt/mod/scorecard/search.md) | Localizar projetos de código aberto suportados pelo OpenSSF Scorecard |
| [x scorecard open](/pt-pt/mod/scorecard/open.md) | Abrir o relatório do OpenSSF Scorecard do projeto especificado |
| [x scorecard update](/pt-pt/mod/scorecard/update.md) | Atualizar os dados do índice local do scorecard |
