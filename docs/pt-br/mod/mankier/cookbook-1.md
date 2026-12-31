---
url: /pt-br/mod/mankier/cookbook-1.md
---

# x mankier - Ferramenta de busca e navegação de páginas man do ManKier

O `x mankier` é uma ferramenta de linha de comando para buscar e navegar por páginas man no ManKier. O ManKier oferece um grande número de páginas man de comandos Unix, e o `x mankier` permite que você acesse e use essas informações de forma conveniente.

## Explicar comandos

Use o comando `explain` ou `e` para explicar um comando de shell:

```bash
x mankier explain ls -l
```

Isso retorna a explicação do comando `ls -l`.

## Buscar páginas man

Use o comando `query` ou `q` para buscar páginas man:

```bash
x mankier query grep
```

Isso busca todas as páginas man que contêm "grep". Você pode usar os parâmetros `-j`, `-c`, `-y` para exibir os resultados nos formatos JSON, CSV e YAML respectivamente. O parâmetro `--app` exibe os resultados em uma interface interativa.

```bash
x mankier query -j grep
x mankier query -c grep
x mankier query -y grep
x mankier query --app grep
```

## Obter detalhes de uma página man

Use o comando `page` para obter informações detalhadas sobre uma página man específica:

```bash
x mankier page grep.1
```

Isso retorna o conteúdo da página man do comando `grep`. Da mesma forma, os parâmetros `-j` e `-y` controlam o formato de saída.

```bash
x mankier page -j grep.1
x mankier page -y grep.1
```

## Obter o conteúdo de uma seção da página man

Use o comando `section` para obter o conteúdo de uma seção específica de uma página man:

```bash
x mankier section grep.1 NAME
```

Isso retorna o conteúdo da seção "NAME" da página man do comando `grep`. Os parâmetros `--json` e `--txt` controlam o formato de saída.

## Obter informações de referência de uma página man

Use o comando `ref` para obter todos os links que apontam para uma página man especificada e que saem dela:

```bash
x mankier ref grep.1
```

Isso retorna todas as informações de link relacionadas à página man `grep.1`. O parâmetro `-j` pode controlar o formato de saída.

## Buscar usando o DuckDuckGo

Use o comando `ddgo` ou `:` combinado com o DuckDuckGo para buscar informações no site do ManKier:

```bash
x mankier : awk
```

Isso usa o DuckDuckGo para buscar informações relacionadas a "awk" no site do ManKier.

::: tip
O ManKier oferece páginas man bem completas de comandos Unix e é um excelente recurso para aprender comandos Linux/Unix
:::

## Mais informações

Visite [https://x-cmd.com/mod/mankier](https://x-cmd.com/mod/mankier) para mais informações.
