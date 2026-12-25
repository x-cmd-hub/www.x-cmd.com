---
url: /pt-pt/mod/se.md
---
# x se

Pesquisar e navegar no Stack Exchange

## Exemplos

Exemplo: pesquisar perguntas sobre 'how to use jq'

```sh
x se search "how to use jq"
```

Exemplo: pesquisar perguntas de bash no Ask Ubuntu

```sh
x se :au "bash loop"
```

Exemplo: pesquisar python json no Stack Overflow

```sh
x se :so "python json"
```

Exemplo: obter resposta da pergunta com ID 75261408

```sh
x se question 75261408
```

Exemplo: ver interativamente as respostas da pergunta

```sh
x se question --app 75261408
```

Exemplo: obter todas as respostas da pergunta

```sh
x se question --showall 75261408
```

Exemplo: obter a resposta por ID

```sh
x se answer 75261409
```

Exemplo: listar todos os sites suportados

```sh
x se site ls
```

Exemplo: ver o domínio do site stackoverflow

```sh
x se site domain stackoverflow
```

## Subcomandos

| Nome | Descrição |
| ------- | ------- |
| [x se search](/pt-pt/mod/se/search.md) | Pesquisar as perguntas que atendem a certos critérios |
| [x se question](/pt-pt/mod/se/question.md) | Obter a resposta da pergunta |
| [x se answer](/pt-pt/mod/se/answer.md) | Obter a resposta indicada |
| [x se site](/pt-pt/mod/se/site.md) | Ver a lista de sites |
| [x se ddgo](/pt-pt/mod/se/ddgo.md) | Pesquisar informações relevantes no site Stack Exchange usando o DuckDuckGo |
