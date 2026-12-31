---
url: /pt-br/mod/scorecard.md
---
# x scorecard

O OpenSSF Scorecard é um projeto desenvolvido pela Open Source Security Foundation (OpenSSF) que automatiza a avaliação da segurança e da conformidade com as boas práticas em projetos de código aberto.

O módulo `x scorecard` tenta encapsular o serviço de API do scorecard.dev em comandos mais simples para ajudar desenvolvedores e usuários a usar melhor o Scorecard e identificar possíveis riscos de segurança.


::: tip
Executar `x scorecard help` fornece ajuda para o comando scorecard
:::


## Exemplo

Exibir o OpenSSF Scorecard do projeto github.com/ossf/scorecard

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

## Uso

```sh
x scorecard [SUB_COMMAND] <#n>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#n` | estende o subcomando ou as opções de `scorecard` |


## Subcomando

| Nome | Descrição |
| ------- | ------- |
| [x scorecard info](/pt-br/mod/scorecard/info.md) | Exibir o OpenSSF Scorecard de software de código aberto |
| [x scorecard search](/pt-br/mod/scorecard/search.md) | Localizar projetos de código aberto suportados pelo OpenSSF Scorecard |
| [x scorecard open](/pt-br/mod/scorecard/open.md) | Abrir o relatório do OpenSSF Scorecard do projeto especificado |
| [x scorecard update](/pt-br/mod/scorecard/update.md) | Atualizar os dados do índice local do scorecard |
