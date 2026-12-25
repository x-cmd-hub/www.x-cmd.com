---
url: /pt-pt/mod/cht/cookbook-1.md
---

# x cht - Guia rápido de linha de comandos para desenvolvedores

## Introdução

O módulo `x cht` é uma poderosa ferramenta de linha de comandos que ajuda desenvolvedores a consultar rapidamente guias rápidos de vários comandos e linguagens de programação. A fonte de dados do módulo é o [cheat.sh](https://cht.sh/), uma base de conhecimento mantida pela comunidade que contém numerosas linguagens de programação, sistemas de base de dados e comandos Unix/Linux. O `x cht` oferece exemplos concisos e claros para consulta rápida e pesquisa de recursos específicos, como uma "folha de consulta" que tu levas junto.

::: tip
Comparado à longa documentação de ajuda, o `x cht` oferece exemplos de uso mais concisos e fáceis de entender, ajudando-te a dominar rapidamente o uso dos comandos. Ele complementa o `x tldr` e a documentação de ajuda tradicional:
- `x tldr`: oferece os exemplos curtos mais usados
- Documentação de ajuda: oferece explicações detalhadas
- `x cht`: cobre diversos recursos e usos dos comandos
:::


## Principais recursos

O `x cht` oferece os seguintes recursos principais:

:::: ul

::: li **Consulta direta**
Executa `x cht <command|language>` para obter a folha de um comando ou de uma linguagem — por exemplo, `x cht ls`, `x cht python`.
:::

::: li **Pesquisa por palavra-chave**
`x cht -s <keyword>` procura folhas com opções de não diferenciar maiúsculas de minúsculas, recursiva e de limite de palavra — por exemplo, `x cht -s python`, `x cht -s -r regex`.
:::

::: li **Tipos especiais de folha**
Também disponíveis:

- `x cht :learn <language>` — introduções no estilo `learn-x-in-minutes`
- `x cht :1line <language>` — coleções de one-liners
- `x cht :weirdness <language>` — trechos estranhos ou divertido

:::

::::

## Exemplos de uso

Aqui vão alguns exemplos de uso do `x cht`:

::::ul

::: li Obter o guia rápido do comando `ls`:

```bash
x cht ls
```
:::

::: li Obter o guia rápido da linguagem Python:

```bash
x cht python
```
:::

::: li Procurar guias rápidos que contenham a palavra-chave "regex" (procura sem diferenciar maiúsculas de minúsculas e recursiva):

```bash
x cht -s -i -r regex
```
:::

::: li Obter o guia rápido de Python para iniciantes:

```bash
x cht :learn python
```
:::

::: li Obter a coleção de one-liners de Python:

```bash
x cht :1line python
```
:::

::: li Listar todos os guias rápidos disponíveis:

```bash
x cht -l
```
:::

::: li Ver a informação de ajuda do `x cht`:

```bash
x cht -h  # ou x cht --help ou x cht :h
```
:::

::::


## Resumo

O `x cht` é uma ferramenta de linha de comandos eficiente e conveniente que ajuda desenvolvedores a consultar rapidamente guias rápidos de vários comandos e linguagens de programação, melhorando muito a eficiência do desenvolvimento. Com comandos concisos e uma poderosa capacidade de pesquisa, o `x cht` torna-se um assistente competente no teu processo de desenvolvimento. É recomendável usá-lo em combinação com o `x tldr` e a documentação de ajuda para obter informações mais completas.
