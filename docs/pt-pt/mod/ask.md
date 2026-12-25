---
url: /pt-pt/mod/ask.md
---
# x ask

Envia um pedido à IA e obtém uma resposta.



Características:
- Filtra explicações e raciocínios desnecessários, devolvendo apenas o resultado limpo
- Suporta geração de código, processamento de texto, perguntas e respostas e muito mais


::: tip Boas práticas:
1. Sê específico no teu pedido para obteres resultados diretos
2. Especifica a linguagem de programação ao pedires código
3. Devolve um código de saída diferente de zero em caso de falha, compatível com scripts
:::


## Exemplos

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

## Utilização

```sh
x ask
```