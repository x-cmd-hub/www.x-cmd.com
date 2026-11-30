---
url: /mod/tldr/cookbook-2.md
---

# TLDR in the Age of AI

Nowadays, there are plenty of solutions for querying and generating commands using large language models (LLMs).

For example, the [co module `alias ,=co`)](/mod/co.md) or [`@gemini`](/mod/gemini.md) provided by x-cmd can generate smart commands:

```bash
, create gitlab repo
```

```bash
@gemini create gitlab repo
```

## Avoiding LLM Hallucinations: Combine with TLDR for Reliability

For some niche or complex commands, LLMs may generate incorrect or "hallucinated" commands. In such cases, you can provide authoritative TLDR content as supplemental knowledge to the LLM, improving the accuracy of generated results.

```bash
x tldr gh-issue | @gemini -p "create all issues labeled beginner"
```

## As a Knowledge Base: Quickly Filter and Understand Related Commands

TLDR is also an excellent command knowledge base. You can use fuzzy search to quickly filter and understand related commands:

```bash
x tldr fz
```

## Enhance Fuzzy Search with Search Engines

You can also combine with search engines to further improve the fuzzy search experience:

```bash
x tldr bing
```
