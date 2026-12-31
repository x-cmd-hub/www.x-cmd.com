---
url: /pt-br/mod/gg.md
---
# x gg

Pesquise na web usando o Google Gemini AI. Combina a Pesquisa do Google com respostas geradas por IA.

Suporta vários formatos de saída (markdown, texto bruto), citação de fontes e seleção de modelo.

Os resultados são armazenados em cache por 1 hora por padrão.


::: tip Modos de saída:
--md: Formato Markdown (padrão em TTY)

--raw: Texto simples sem formatação

--source: Incluir URLs de origem (padrão: modo concorrente)

--source-detail: Incluir origem com pré-visualização do conteúdo

--source-raw: Incluir apenas URLs de origem

--no-source: Sem URLs de origem



Modelos: gemini-2.5-pro, gemini-2.5-flash, gemini-2.0-flash

Provedores: gemini (padrão), hub
:::


## Exemplo

Exemplo: pesquisar uma introdução ao x-cmd

```sh
x gg "What is x-cmd?"
```

Exemplo: pesquisar sem URLs de origem

```sh
x gg --no-source "Who won the euro 2024?"
```

Exemplo: obter resposta formatada em markdown

```sh
x gg --md "Explain quantum computing"
```

Exemplo: obter saída de texto bruto sem formatação

```sh
x gg --raw "Current bitcoin price"
```

Exemplo: pesquisar com URLs de origem

```sh
x gg --source "Latest AI news"
```

Exemplo: pesquisar com conteúdo de origem detalhado

```sh
x gg --source-detail "Python tutorial"
```

Exemplo: usar um modelo específico para perguntas complexas

```sh
x gg --model gemini-2.5-pro "Complex math problem"
```

Exemplo: usar o modelo flash para uma resposta mais rápida

```sh
x gg --model gemini-2.5-flash "Quick answer"
```

Exemplo: definir o tempo de cache em 5 minutos

```sh
x gg --cache-time 5m "Weather today"
```

Exemplo: definir o tempo de cache em 1 dia para conteúdo estável

```sh
x gg --cache-time 1d "Historical facts"
```

Exemplo: usar o provedor hub para pesquisa empresarial

```sh
x gg --provider hub "Enterprise search"
```

Exemplo: enviar texto para o gg por pipe para obter uma explicação

```sh
echo "Explain this code" | x gg --md
```

## Uso

```sh
x gg <#1>
```

## Argumento

| Argumento | Descrição |
| ------- | ------- |
| `#1` | Consulta de pesquisa ou conteúdo solicitado |
