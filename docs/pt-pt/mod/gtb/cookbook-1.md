---
url: /pt-pt/mod/gtb/cookbook-1.md
---

# x gtb - pesquisa e navegação de ebooks do Project Gutenberg

O módulo `x gtb` oferece uma interface de linha de comandos prática para procurar e navegar por ebooks no Project Gutenberg. O Project Gutenberg é uma grande biblioteca digital com uma vasta coleção de livros de domínio público.

## Procurar livros

Tu podes usar o comando `search` ou `s` para procurar livros que atendam a critérios específicos.

```bash
x gtb search [keyword]
```

Por exemplo, para procurar livros que contenham "Dumas":

```bash
x gtb search Dumas
```

Tu podes usar o parâmetro `--csv` para imprimir os resultados em formato CSV, ou o parâmetro `--app` para ver os resultados numa UI interativa:

```bash
x gtb search --csv Dumas  # Saída no formato CSV
x gtb search --app Dumas  # Visualização em UI interativa
```

## Ver os metadados do livro

O comando `meta` permite ver o local de armazenamento dos dados dos livros e listar todos eles:

```bash
x gtb meta
```

Tu podes usar o subcomando `which` para ver o local de armazenamento dos dados dos livros:

```bash
x gtb meta which
```

Da mesma forma, o subcomando `ls` lista todos os livros e aceita os parâmetros `--csv` e `--app`:

```bash
x gtb meta ls  # Listar todos os livros
x gtb meta ls --csv # Saída no formato CSV
x gtb meta ls --app # Visualização em UI interativa
```

## Procurar usando o DuckDuckGo

O comando `x gtb : [keyword]` usa o DuckDuckGo para procurar informações relacionadas no site do Project Gutenberg:

```bash
x gtb : dumas  # Procurar "dumas" no DuckDuckGo
```

## Obter o conteúdo de texto do livro

O comando `txt` obtém o conteúdo de texto original de um livro indicado:

```bash
x gtb txt [book_id]
```

Por exemplo, para obter o conteúdo de texto do livro com ID 100:

```bash
x gtb txt 100
```

## Navegar pelos livros interativamente

O comando `show` permite navegar pelo conteúdo do livro interativamente:

```bash
x gtb show [book_id]
```

Por exemplo, para navegar interativamente pelo livro com ID 100:

```bash
x gtb show 100
```

## Abrir o livro no navegador

O comando `open` abre o livro no navegador predefinido, com suporte a três formatos: EPUB, texto e metadados:

```bash
x gtb open [book_id] [--pub|--txt|--meta]
```

Por exemplo, para abrir a versão EPUB do livro com ID 100 no navegador predefinido:

```bash
x gtb open 100 --pub
```

## Início rápido

Estes são alguns exemplos de comandos `x gtb` mais usados:

::::ul
:::li `x gtb`
Lista todos os livros
:::

:::li `x gtb search Dumas`
Pesquisa livros que contenham "Dumas"
:::

:::li `x gtb : dumas`
Pesquisa "dumas" usando o DuckDuckGo
:::

:::li `x gtb show 100`
Obtém as informações detalhadas do livro com ID 100
:::
::::

::: tip
Para mais usos dos comandos, vê a documentação oficial.
:::

Para mais informações, visita [https://x-cmd.com](https://x-cmd.com)
