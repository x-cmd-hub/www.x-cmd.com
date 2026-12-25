---
url: /pt-pt/mod/scorecard/cookbook-1.md
---

# x scorecard - Avaliação de segurança OpenSSF Scorecard

O OpenSSF Scorecard é um projeto desenvolvido pela Open Source Security Foundation (OpenSSF) que automatiza a avaliação da segurança de projetos de código aberto e da conformidade com boas práticas. O módulo `x scorecard` encapsula o serviço de API scorecard.dev em comandos mais simples, facilitando para desenvolvedores e utilizadores o uso do Scorecard para identificar riscos de segurança potenciais.

## Obter ajuda

Executa o comando `x scorecard help` para obter as informações de ajuda de todos os subcomandos e opções disponíveis.

## Ver a pontuação de segurança do projeto (info/i)

Usa o subcomando `info` ou `i` para ver a pontuação OpenSSF Scorecard de um projeto de código aberto específico. Tu podes especificar o endereço do projeto, como o endereço de um repositório do GitHub.

```bash
x scorecard info github.com/ossf/scorecard
```

Este comando exibe os resultados da pontuação do projeto. Tu também podes usar os parâmetros `--json`, `--yaml`, `--csv` para especificar o formato de saída:

```bash
x scorecard info --json github.com/ossf/scorecard  # Saída no formato JSON
x scorecard info --yaml github.com/ossf/scorecard  # Saída no formato YAML
x scorecard info --csv github.com/ossf/scorecard   # Saída no formato CSV
```

## Procurar projetos compatíveis (search/s)

Usa o subcomando `search` ou `s` para procurar projetos de código aberto compatíveis pelo OpenSSF Scorecard. Tu podes informar palavras-chave para a pesquisa:

```bash
x scorecard search kubernetes
```

## Abrir o relatório do projeto (open)

Usa o subcomando `open` para abrir o relatório OpenSSF Scorecard de um projeto específico:

```bash
x scorecard open github.com/ossf/scorecard
```

Isso abre a página de relatório Scorecard do projeto (se o teu sistema tiver um navegador predefinido configurado).

## Atualizar o índice local (update)

O subcomando `update` é usado para atualizar os dados do índice local do Scorecard, garantindo que tu tenhas as informações mais recentes dos projetos:

```bash
x scorecard update
```

## Exemplos

::::ul
:::li Exibir o OpenSSF Scorecard do projeto
`x scorecard info github.com/ossf/scorecard`
:::

:::li Procurar projetos que contêm a palavra-chave "kubernetes"
`x scorecard search kubernetes`
:::

:::li Abrir o relatório OpenSSF Scorecard do projeto
`x scorecard open github.com/ossf/scorecard`
:::
::::

::: tip
O OpenSSF Scorecard pode ajudar-te a avaliar a segurança de projetos de código aberto
:::

## Mais informações

Visita [https://x-cmd.com](https://x-cmd.com) para mais informações.
