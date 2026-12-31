---
url: /pt-br/mod/tldr/cookbook-2.md
---

# TLDR na era da IA

Hoje em dia, há várias soluções para consultar e gerar comandos usando grandes modelos de linguagem (LLMs).

Por exemplo, o [módulo co `alias ,=co`)](/pt-br/mod/co.md) ou o [`@gemini`](/pt-br/mod/gemini.md) fornecidos pelo x-cmd podem gerar comandos inteligentes:

```bash
, crie um repositório gitlab
```

```bash
@gemini crie um repositório gitlab
```

## Evitando alucinações de LLM: combine com o TLDR para ter confiabilidade

Para alguns comandos de nicho ou complexos, os LLMs podem gerar comandos incorretos ou "alucinados". Nesses casos, você pode fornecer o conteúdo autoritativo do TLDR como conhecimento complementar para o LLM, melhorando a precisão dos resultados gerados.

```bash
x tldr gh-issue | @gemini -p "create all issues labeled beginner"
```

## Como base de conhecimento: filtre e entenda rapidamente os comandos relacionados

O TLDR também é uma excelente base de conhecimento de comandos. Você pode usar a busca difusa para filtrar e entender rapidamente os comandos relacionados:

```bash
x tldr fz
```

## Aprimore a busca difusa com mecanismos de busca

Você também pode combinar com mecanismos de busca para melhorar ainda mais a experiência da busca difusa:

```bash
x tldr bing
```
