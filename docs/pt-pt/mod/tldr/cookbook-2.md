---
url: /pt-pt/mod/tldr/cookbook-2.md
---

# TLDR na era da IA

Hoje em dia, há várias soluções para consultar e gerar comandos usando grandes modelos de linguagem (LLMs).

Por exemplo, o [módulo co `alias ,=co`)](/pt-pt/mod/co.md) ou o [`@gemini`](/pt-pt/mod/gemini.md) fornecidos pelo x-cmd podem gerar comandos inteligentes:

```bash
, crie um repositório gitlab
```

```bash
@gemini crie um repositório gitlab
```

## Evitar alucinações de LLM: combina com o TLDR para ter fiabilidade

Para alguns comandos de nicho ou complexos, os LLMs podem gerar comandos incorretos ou "alucinados". Nesses casos, tu podes fornecer o conteúdo autoritativo do TLDR como conhecimento complementar para o LLM, melhorando a precisão dos resultados gerados.

```bash
x tldr gh-issue | @gemini -p "create all issues labeled beginner"
```

## Como base de conhecimento: filtra e compreende rapidamente os comandos relacionados

O TLDR também é uma excelente base de conhecimento de comandos. Tu podes usar a pesquisa difusa para filtrar e entender rapidamente os comandos relacionados:

```bash
x tldr fz
```

## Aprimore a pesquisa difusa com mecanismos de pesquisa

Tu também podes combinar com mecanismos de pesquisa para melhorar ainda mais a experiência da pesquisa difusa:

```bash
x tldr bing
```
