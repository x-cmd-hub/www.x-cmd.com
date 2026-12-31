---
url: /pt-br/mod/ask.md
---
# x ask

Envie uma solicitação à IA e obtenha uma resposta.



Características:
- Filtra explicações e raciocínios desnecessários, retornando apenas o resultado limpo
- Suporta geração de código, processamento de texto, perguntas e respostas e muito mais


::: tip Boas práticas:
1. Seja específico na sua solicitação para obter resultados diretos
2. Especifique a linguagem de programação ao solicitar código
3. Retorna código de saída diferente de zero em caso de falha, compatível com scripts
:::


## Exemplo

Exemplo: pedir uma explicação à IA

```sh
x ask "What is quantum mechanics? Answer in one sentence."
```

Exemplo: gerar código Python

```sh
x ask "Write a Python one-liner that prints current timestamp"
```

Exemplo: gerar uma mensagem de Conventional Commits

```sh
x ask "Generate a git commit message for 'fix: corrected typo in README'"

```

Exemplo: traduzir texto, gerar apenas a tradução

```sh
x ask "Translate 'hello world' into French, output translation only"
```

Exemplo: resumir um texto longo em tópicos

```sh
x ask "Summarize the following text in 3 bullet points: ..."

```

## Uso

```sh
x ask
```